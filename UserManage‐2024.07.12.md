一、需求描述：
现在你做一个需求，一个用户管理模块，增删改查列表，一个5个接口，接口要符合 restful 规范，数据层自己 mock 一份数据就好，mock 数据为： <br />
const Users = [
    {
        id: 1,
        name: '张三',
        age: 18
    },
    {
        id: 2,
        name: '李四',
        age: 20
    },
    {
        id: 3,
        name: '王五',
        age: 22
    }
]

二、初始Url：http://localhost:3000 ，请求方式：RESTful API <br />


三、接口设计： <br />
1.查询用户列表:返回所有的用户数据 <br />
    url：http://localhost:3000/users <br />
    请求方式：GET <br />
    请求参数：无 <br />
    响应成功：<br />
    status：200 OK <br />
    响应体：`Array<Object>` <br />
    id：`number（用户id）` <br />
    name：`string（用户姓名）`<br />
    age：`number（年龄）`<br />
示例：<br />
`[
  {
    "id": 1,
    "name": "张三",
    "age": 18
  },
  {
    "id": 2,
    "name": "李四",
    "age": 20
  }，
 {
    "id": 3,
    "name": "王五",
    "age": 22
  }
]`<br />

2.查询单个用户:根据id查询单个用户 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式：GET <br />
    请求参数：id:`number (用户id)` <br />
    响应成功： <br />
    status：200 OK <br />
    响应体：`Object` <br />
    id：`number（用户id）` <br />
    name：`string（用户姓名）`<br />
    age：`number（年龄）`<br />
示例：<br />
`{
  "id": 1,
  "name": "张三",
  "age": 18
}`<br />
响应失败：<br />
status：404 not found<br />
error：User not found<br />
响应体：`Object` <br />
示例：<br />
`{
 "error":"User not found"
}`<br />

3.增加用户：接收用户数据并添加到用户列表 <br />
    URL: http://localhost:3000/users <br />
    请求方式: POST <br />
    请求参数：name `string (用户名称)`，age `number (年龄)` 示例：{"name":"name","age":age} <br />
    响应成功： <br />
    status：201 Created <br />
    响应体：`Object` <br />
    id：`number（用户id）` <br />
    name：`string（用户姓名）`<br />
    age：`number（年龄）`<br />
示例：<br />
`{
  "id": 4,
  "name": "赵六",
  "age": 24
}`<br />

4.删除用户：根据id删除指定用户信息 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式: DELETE <br />
    请求参数：id `number (用户id)`  <br />
    响应成功： <br />
    status：200 OK <br />
    响应体：`Object` <br />
示例：<br />
`{
  "message": "User delete"
}`<br />
响应失败：<br />
    status：404 Not Found <br />
    error：User not found <br />
    响应体：`Object` <br />
示例：
`{
  "error": "User not found"
}`<br />

5.修改用户：根据id修改用户信息 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式: PUT <br />
    请求参数：id `number (用户id)`，name `string (修改后的用户名称)`，age `number (修改后的年龄)` <br />
    响应成功： <br />
    status：200 OK <br />
    响应体：`Object` <br />
    id：`number（用户id）` <br />
    name：`string（用户姓名）`<br />
    age：`number（年龄）`<br />
示例：<br />
`{
  "id": 3,
  "name": "赵六",
  "age": 25
}`<br />
响应失败：<br />
status： 404 Not Found <br />
error：User not found <br />
响应体：`Object` <br />
示例：<br />
`{
  "error": "User not found"
}`

