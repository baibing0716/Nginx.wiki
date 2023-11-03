> Nginx中内存基本都是来自内存池---万物皆池化---报告ngx_buff_t也是需要从内存池申请资源
# 1. nginx中string定义
```
// 起始地址 + len 表示string
typedef struct {
    size_t      len;
    u_char     *data;
} ngx_str_t;

// 和普通的常量字符串兼容通过宏
#define ngx_string(str)           { sizeof(str) - 1,  (u_char *) str }                // ngx_str_t  str = ngx_string("hello world");

// 定义空字符串
#define ngx_null_string           {0,   NULL}                                         // ngx_str_t  str = ngx_null_string();
```
# 2. nginx中array定义
## 2.1 基本数据结构的重定义
```
// 重命名基本数据类型
    typedef unsigned int     size_t;
    typedef int              ptrdiff_t;
    typedef int              intptr_t;
     
    typedef intptr_t        ngx_int_t;    
```
## 2.2 数组结构的定义
![数组](https://img-blog.csdnimg.cn/6676e64b1d3c491ea8885003e6ef682d.png)
```
// nginx的数组也要从内存池分配，将分配nalloc个大小为size的小空间，实际分配的内存(nalloc * size)
struct ngx_array_s {
    void        *elts;              //数组数据区起始位置
    ngx_uint_t   nelts;             //实际存放的元素个数
    size_t       size;              //每个元素大小
    ngx_uint_t   nalloc;            //数组所含空间个数，即实际分配的小空间的个数
    ngx_pool_t  *pool;              //该数组在此内存池中分配
};
------------------------------------------------------------------------------------------------------------------------
// 数组的API
//创建数组，从内存池pool中分配n * size大小区域作为数据区并初始化创建的数组
ngx_array_t* ngx_array_create(ngx_pool_t *p, ngx_uint_t n, size_t size);                   // 示例： ngx_array_t* arr = ngx_array_create(p, 5, 10);
 
//销毁数组
void ngx_array_destroy(ngx_array_t *a);
 
//向数组中添加元素
void* ngx_array_push(ngx_array_t *a);
void* ngx_array_push_n(ngx_array_t *a, ngx_uint_t n);
 
//初始化数组array，从内存池pool中分配n * size大小区域作为数据区并初始化array (对外不暴露)
static ngx_inline ngx_int_t ngx_array_init(ngx_array_t *array, ngx_pool_t *pool, ngx_uint_t n, size_t size);
------------------------------------------------------------------------------------------------------------------------
实现详见：ngx_arrary.h 和 ngx_arrary.c文件
```
## 2.3 nginx中非常常用内存中的缓冲区定义
```
// 内存缓冲区的作用： send/recv HTTP数据信息
struct ngx_buf_s {
    u_char          *pos;           /* 待处理数据的开始标记  */
    u_char          *last;          /* 待处理数据的结尾标记 */
    off_t            file_pos;	    /* 处理文件时，待处理的文件开始标记  */
    off_t            file_last;	    /* 处理文件时，待处理的文件结尾标记  */
 
    u_char          *start;         /* 缓冲区开始的指针地址 */
    u_char          *end;           /* 缓冲区结尾的指针地址 */
    ngx_buf_tag_t    tag;           /* 缓冲区标记地址，是一个void类型的指针 */
    ngx_file_t      *file;	    /* 引用的文件 */
    ngx_buf_t       *shadow;
 
    unsigned         temporary:1;	 /* 标志位，为1时，此buff内容可修改 */
  
    unsigned         memory:1;   	 /* 标志位，为1时，此buff内容只读 */
     
    unsigned         mmap:1;		 /* 标志位，为1时，mmap映射过来的内存，不可修改 */
 
    unsigned         recycled:1;	 /* 标志位，为1时，可回收 */
    unsigned         in_file:1;		 /* 标志位，为1时，表示处理的是文件 */
    unsigned         flush:1;		 /* 标志位，为1时，表示需要进行flush操作 */
    unsigned         sync:1;		 /* 标志位，为1时，表示可以进行同步操作，容易引起堵塞 */
    unsigned         last_buf:1;	 /* 标志位，为1时，表示为缓冲区链表ngx_chain_t上的最后一块待处理缓冲区 */
    unsigned         last_in_chain:1;    /* 标志位，为1时，表示为缓冲区链表ngx_chain_t上的最后一块缓冲区 */
 
    unsigned         last_shadow:1;	 /* 标志位，为1时，表示是否是最后一个影子缓冲区 */
    unsigned         temp_file:1;	 /* 标志位，为1时，表示当前缓冲区是否属于临时文件 */
 
    /* STUB */ int   num;
};
```
## 2.4 nginx对内存缓冲池的管理数据结构---ngx_chain_t链表结构管理链表
![缓冲区链表](https://img-blog.csdnimg.cn/c5863620d7794a358186c70c8aee0910.png)
```
struct ngx_chain_s {
    ngx_buf_t    *buf;
    ngx_chain_s  *next;
};
------------------------------------------------------------------------------------------------------------------------
//创建一个缓冲区。需要传入pool和buf的大小, 传入pool和buf大小
ngx_buf_t* ngx_create_temp_buf(ngx_pool_t *pool, size_t size);
 
//创建单个缓冲区的链表结构。单独创建缓冲区ngx_buf_t是没法形成回收和管理机制的。
//所以需要创建ngx_chain_t缓冲区链表结构，用来管理整个缓冲区。
ngx_chain_t* ngx_alloc_chain_link(ngx_pool_t *pool);
 
//批量创建多个buf，并且用链表串起来.当我们需要的缓冲区非常大的时候，可以通过此方法
ngx_chain_t* ngx_create_chain_of_bufs(ngx_pool_t *pool, ngx_bufs_t *bufs);
 
//将其它缓冲区链表放到已有缓冲区链表结构的尾部
ngx_int_t ngx_chain_add_copy(ngx_pool_t *pool, ngx_chain_t **chain, ngx_chain_t *in);
 
//从空闲的buf链表上，获取一个未使用的buf链表
ngx_chain_t* ngx_chain_get_free_buf(ngx_pool_t *p, ngx_chain_t **free);
 
//释放缓冲区链表
ngx_free_chain(pool, cl)：直接交还给Nginx内存池的pool->chain空闲buf链表
ngx_chain_update_chains： 可以交还给自定义的空闲链表上
------------------------------------------------------------------------------------------------------------------------
详见 ngx_buf.h和ngx_buf.c文件
```
# 3. nginx的链表
![创建链表](https://img-blog.csdnimg.cn/91ddfa7eb1884ff0839c11d5a1c47cec.png)
![链表视图](https://img-blog.csdnimg.cn/5751993640ef4dc890328c2db63fa683.png)
```
typedef struct ngx_list_part_s ngx_list_part_t;
 
struct ngx_list_part_s {      //链表节点结构
    void             *elts;   //指向该节点实际的数据区(该数据区中可以存放nalloc个大小为size的元素)
    ngx_uint_t        nelts;  //实际存放的元素个数
    ngx_list_part_t  *next;   //指向下一个节点
};
 
typedef struct{               //链表头结构
    ngx_list_part_t  *last;   //指向链表最后一个节点(part)
    ngx_list_part_t   part;   //链表头中包含的第一个节点(part)
    size_t            size;   //每个元素大小
    ngx_uint_t        nalloc; //链表所含空间个数，即实际分配的小空间的个数
    ngx_pool_t       *pool;   //该链表节点空间在此内存池中分配
}ngx_list_t;
------------------------------------------------------------------------------------------------------------------------
//创建链表, n就是ngx_list_t.size, size就是ngx_list_t.nalloc
ngx_list_t* ngx_list_create(ngx_pool_t *pool, ngx_uint_t n, size_t size);
 
//添加元素
void*ngx_list_push(ngx_list_t *l)

//初始化链表 (对外不暴露)
static ngx_inline ngx_int_t ngx_list_init(ngx_list_t *list, ngx_pool_t *pool, ngx_uint_tn, size_t size);
------------------------------------------------------------------------------------------------------------------------
详见ngx_list.h和ngx_list.c
```
# 4. nginx如何定义、解析HTTP的头部信息
## 4.1 针对http头的元素结构进行抽象
```
typedef struct {
    ngx_uint_t    hash;                                  # hash用于快速检索到头部
    ngx_str_t     key;                                   # key存储头部名称
    ngx_str_t     value;                                 # value存储对应的值
    u_char        *lowcase_key;                          # 指向HTTP头部名称的大小写
} ngx_table_elt_t;
```
## 4.2 利用ngx_table_elt_t对http请求结构体定义
```
typedef struct {
    // 链表结构体，
    ngx_list_t                        headers;			
 
    // 自定义请求头声明
    ngx_table_elt_t                  *ts;	
 
    // 解析函数执行后 存储host的数据，
    ngx_table_elt_t                  *host;	
    ngx_table_elt_t                  *connection;
    ngx_table_elt_t                  *if_modified_since;
    ngx_table_elt_t                  *if_unmodified_since;
    ......
} ngx_http_headers_in_t;
```
## 4.3 针对ngx_http_headers_in_t庞大的数据结构如何解析
```
typedef struct {
    ngx_str_t                         name;	        // 请求头名
    ngx_uint_t                        offset;		// key在整个结构中偏移量
    ngx_http_header_handler_pt        handler;		// 回调函数
} ngx_http_header_t;
 
// 解析相对应请求头的结构体
ngx_http_header_t  ngx_http_headers_in[] = {
   
    // 声明自定义请求头 key offset(计算字段偏移量) 回调函数
    { ngx_string("ts"), offsetof(ngx_http_headers_in_t, ts),                
                 ngx_http_process_unique_header_line },
 
    { ngx_string("Host"), offsetof(ngx_http_headers_in_t, host),
                 ngx_http_process_host },
	....(省略)
};
```
## 4.4 回调函数的实现
```
static ngx_int_t ngx_http_process_unique_header_line(ngx_http_request_t *r, ngx_table_elt_t *h, ngx_uint_t offset)
{
    ngx_table_elt_t  **ph;

    ph = (ngx_table_elt_t **) ((char *) &r->headers_in + offset);              // 利用地址偏移计算key对应的value，

    if (*ph == NULL) {
        *ph = h;
        return NGX_OK;
    }

    ngx_log_error(NGX_LOG_INFO, r->connection->log, 0,
                  "client sent duplicate header line: \"%V: %V\", "
                  "previous value: \"%V: %V\"",
                  &h->key, &h->value, &(*ph)->key, &(*ph)->value);

    ngx_http_finalize_request(r, NGX_HTTP_BAD_REQUEST);

    return NGX_ERROR;
}
```