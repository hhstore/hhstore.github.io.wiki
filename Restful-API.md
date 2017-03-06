
# restful API 设计:

## 参考:

- [github-v3接口](https://developer.github.com/v3/)
- [知乎-撰写安全合格的REST API](https://zhuanlan.zhihu.com/p/20034107)
- [知乎-REST 架构该怎么生动地理解？](https://www.zhihu.com/question/27785028)
- [PATCH和PUT方法的区别？](https://segmentfault.com/q/1010000005685904)


## HTTP协议提供了很多methods来操作数据：

- GET: 获取某个资源，GET操作应该是`幂等（idempotence）`的，且无副作用。
- POST: 创建一个新的资源。
- PUT: 替换某个已有的资源。PUT操作虽然有副作用，但其应该是`幂等`的。
- PATCH（RFC5789）: 修改某个已有的资源。
- DELETE：删除某个资源。DELETE操作有副作用，但也是`幂等`的。

## Headers:

对于REST API，有一些HTTP headers很重要：

- Accept：服务器需要返回什么样的content。如果客户端要求返回"application/xml"，服务器端只能返回"application/json"，那么最好返回status code 406 not acceptable（RFC2616），当然，返回application/json也并不违背RFC的定义。一个合格的REST API需要根据Accept头来灵活返回合适的数据。

- If-Modified-Since/If-None-Match：如果客户端提供某个条件，那么当这条件满足时，才返回数据，否则返回304 not modified。比如客户端已经缓存了某个数据，它只是想看看有没有新的数据时，会用这两个header之一，服务器如果不理不睬，依旧做足全套功课，返回200 ok，那就既不专业，也不高效了。

- If-Match：在对某个资源做`PUT/PATCH/DELETE`操作时，服务器应该要求客户端提供`If-Match头`，只有客户端提供的`Etag`与服务器对应资源的Etag一致，才进行操作，否则返回412 precondition failed。这个头非常重要，下文详解。


## 示例:

- [github-v3 用户接口](https://developer.github.com/v3/users/)

```

GET /users/:username

# 获取单一登录用户:
GET /user

PATCH /user

# 获取全部用户:
GET /users


```


- [issues 接口](https://developer.github.com/v3/issues/)


```

# List all issues assigned to the authenticated user across all visible repositories including owned repositories, member repositories, and organization repositories:
GET /issues

# List all issues across owned and member repositories assigned to the authenticated user:
GET /user/issues

# List all issues for a given organization assigned to the authenticated user:
GET /orgs/:org/issues

# List issues for a repository
GET /repos/:owner/:repo/issues

# Get a single issue
GET /repos/:owner/:repo/issues/:number

# Create an issue
POST /repos/:owner/:repo/issues

# Edit an issue
PATCH /repos/:owner/:repo/issues/:number

# Lock an issue
PUT /repos/:owner/:repo/issues/:number/lock

# Unlock an issue
DELETE /repos/:owner/:repo/issues/:number/lock


```

- [commits 接口](https://developer.github.com/v3/git/commits/)




