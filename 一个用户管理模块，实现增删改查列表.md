一、需求描述：
现在你做一个需求，一个用户管理模块，增删改查列表，一个5个接口，接口要符合 restful 规范，数据层自己 mock 一份数据就好，mock 数据为：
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

二、初始Url：http://localhost:3000 ，请求方式：RESTful API


三、接口设计：
1.查询用户列表:返回所有的用户数据
    url：/users
    请求方式：GET

2.查询单个用户:根据id查询单个用户
    URL: /users/:id
    请求方式：GET

3.增加用户：接收用户数据并添加到用户列表
    URL: /users
    请求方式: POST

4.删除用户：根据id删除指定用户信息
    URL: /users/:id
    请求方式: DELETE

5.修改用户：根据id修改用户信息
    URL: /users/:id
    请求方式: PUT