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
    响应参数： <br />
`[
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
]`

2.查询单个用户:根据id查询单个用户 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式：GET <br />
    请求参数：id（用户id） <br />
    响应参数： <br />
`{
  "id": 1,
  "name": "张三",
  "age": 18
}`

3.增加用户：接收用户数据并添加到用户列表 <br />
    URL: http://localhost:3000/users <br />
    请求方式: POST <br />
    请求参数：name（用户名称），age（年龄）{"name":"name","age":age} <br />
    相应参数： <br />
`{
  "id": 4,
  "name": "赵六",
  "age": 24
}`

4.删除用户：根据id删除指定用户信息 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式: DELETE <br />
    请求参数：id（用户id） <br />
    响应参数： <br />
`{
  "message": "User delete"
}`

5.修改用户：根据id修改用户信息 <br />
    URL: http://localhost:3000/users/:id <br />
    请求方式: PUT <br />
    请求参数：id（用户id），name（修改后的用户名称），age（修改后的年龄） <br />
    响应参数： <br />
`{
  "id": 3,
  "name": "赵六",
  "age": 25
}`

