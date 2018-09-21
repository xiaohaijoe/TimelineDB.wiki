# TimelineDB 简单介绍
TimelineDB是一个面向node.js的orm数据库操作框架，非完美移植于ThinkPHP 5.0的数据库框架<br>
主要特性包括：<br>
1. 类拆分为Connection（连接器）/Query（查询器）/Builder（SQL生成器）
2. Query对象查询
3. 链式操作
4. 抛弃node.js异步操作，避免Promise回调地狱

## 运行Demo方法：
1. 补充数据库配置信息（host,user,password,database）
2. 导入./test.sql
3. cnpm install
4. npm run dev

# 详细说明
## 初始化
```
import Connection from './database/connection'
let config = {
    host: 'xxx.xxx.xxx.xxx',
    user: 'root',
    password: 'xxxxxx',
    database: 'xxxx',
};
Connection.initConnection(config);
```

## 基本使用
直接使用数据库运行原生SQL操作
```
await DB.query('select * from test_user where username = ?', ['hello']);
await DB.query('insert into test_user (username,password) values (?,?)', ['hello', '123456222']);
```

## 查询构造器
### 查询数据
```
await DB.table('test_user').where('id', 1).find();
```
相当于SQL语句:
```
SELECT * FROM test_user WHERE  id = 1 LIMIT 1  
```
查询数据集使用：
```
await DB.table('test_user').where('username', 'hello').select();
```
查询某个字段的值可以用：
```
await DB.table('test_user').where('id', 1).value('username');
```

### 添加数据
使用 Db 类的 insert 方法向数据库提交数据：
```
await DB.table('test_user').insert({"username": "hello","password": "123456","add_time": new Date().getTime() / 1000});
```
或者直接使用insertGetId方法新增数据并返回主键值：
```
await DB.table('test_user'). insertGetId({"username": "hello","password": "123456","add_time": new Date().getTime() / 1000});
```

### 更新数据
更新数据表中的数据：
```
await DB.table('test_user').where('id', 1).update({"password": "1234422"});
```
更新某个字段的值：
```
await DB.table('test_user').where('id',1).setField('age',32);
```
自增或自减一个字段的值：
```
// 如果第二个参数不填，则默认为1
await DB.table('test_user').where('id',1).setInc('age');
await DB.table('test_user').where('id',1).setInc('age',2);
await DB.table('test_user').where('id',1).setDec('age',2);
await DB.table('test_user').where('id',1).inc('age',2).update();
await DB.table('test_user').where('id',1).dec('age',2).update();
// 不支持
await DB.table('test_user').where('id',1).exp('username','UPPER(username)').update();  
// 支持  
await DB.table('test_user').where('id',1).update({"username" : ['exp' ,'UPPER(username)']})
```

### 删除数据
await DB.table('test_user').where('username', 'hello').delete();

### 查询方法
可以使用where方法进行AND条件查询：
```
await DB.table('test_user').where('username','like','%hello').where('id',1).find();
```
多字段相同条件的AND查询可以简化为如下方式：
```
await DB.table('test_user').where('username&nickname','like','%hello%').find();
```
使用whereOr方法进行OR查询：
```
await DB.table('test_user').where('username','like','%hello%').whereOr('age','>',5).find();
```
多字段相同条件的OR查询可以简化为如下方式：
```
await DB.table('test_user').where('username|nickname', 'like', '%hello%').find();
```

### 查询语法
查询表达式的使用格式：
```
where('字段名','表达式','查询条件');
whereOr('字段名','表达式','查询条件');
```
表达式不分大小写，支持的查询表达式有下面几种，分别表示的含义是：<br>
```
    // 表达式	        含义
    // EQ、=  	        等于（=）
    // NEQ、<>	        不等于（<>）
    // GT、>	            大于（>）
    // EGT、>=	        大于等于（>=）
    // LT、<	            小于（<）
    // ELT、<=	        小于等于（<=）
    // LIKE	            模糊查询
    // [NOT] BETWEEN	（不在）区间查询
    // [NOT] IN	        （不在）IN 查询
    // [NOT] NULL	    查询字段是否（不）是NULL
    // [NOT] EXISTS	    EXISTS查询
    // EXP	            表达式查询，支持SQL语法
    // 以下暂不支持
    // > time	        时间比较
    // < time	        时间比较
    // between time	    时间比较
    // notbetween time	时间比较
```
#### EQ ：等于（=）
```
where('id','eq',100);
where('id','=',100);
where('id',100);
```
#### NEQ： 不等于（<>）
```
where('id','gt',100);
where('id','>',100);
```
#### [NOT] BETWEEN ：同sql的[not] between
查询条件支持字符串或者数组，例如：
```
where('id','between','1,8');
where('id','between',[1,8]);
// 查询条件就变成 id BETWEEN 1 AND 8
```
#### [NOT] IN： 同sql的[not] in
查询条件支持字符串或者数组，例如：
```
where('id','not in','1,5,8');
where('id','not in',[1,5,8]);
// 查询条件就变成 id NOT IN (1,5, 8)
```
#### [NOT] NULL 
查询字段是否（不）是Null，例如：
```
where('name', null);
where('title','null');
where('name','not null');
```
如果你需要查询一个字段的值为字符串null或者not null，应该使用：
```
where('title','=', 'null');
where('name','=', 'not null');
```
#### EXP：表达式
支持更复杂的查询情况 例如：
```
where('id','in','1,3,8');
```
可以改成：
```
where('id','exp',' IN (1,3,8) ');
```

### 链式操作
数据库提供的链式操作方法，可以有效的提高数据存取的代码清晰度和开发效率，并且支持所有的CURD操作。
使用也比较简单，假如我们现在要查询一个User表的满足状态为1的前10条记录，并希望按照用户的创建时间排序 ，代码如下：
```
await DB.table('test_user').where('username','hello').order('add_time desc').limit(10).select();
```
这里的where、order和limit方法就被称之为链式操作方法，除了select方法必须放到最后一个外（因为select方法并不是链式操作方法），链式操作的方法调用顺序没有先后，例如，下面的代码和上面的等效：
```
await DB.table('test_user').order('add_time desc').limit(10).where('username','hello').select();
```
其实不仅仅是查询方法可以使用连贯操作，包括所有的CURD方法都可以使用，例如：
```
await DB.table('test_user').order('add_time desc').where('username','hello').find();
await DB.table('test_user').where('username','hello').delete();
```

#### where
##### 数组条件
可以通过数组方式批量设置查询条件。
```
let where = {};
where['id'] = 1;
where['username'] = 'hello';
where['age'] = ['between', '2,50'];
// 把查询条件传入查询方法
await DB.table('test_user').where(where).select();
```
##### 表达式条件
使用字符串条件直接查询和操作，例如：
```
await DB.table('test_user').where("age > 1 AND username = 'username'").find();
await DB.table('test_user').where("age > :age AND username = :username").bind({
            'age': 4,
            "username": 'hello'
        }).find();
```
### table
table方法主要用于指定操作的数据表。
如果需要对多表进行操作，可以这样使用：
```
let res = await DB.table('test_user user, test_score score').where('user.id = score.user_id').select();
```
为了尽量避免和mysql的关键字冲突，可以建议使用数组方式定义，例如：
```
await DB.table({"test_user": "user","test_score": "score").where('user.id = score.user_id').select();
```

### field
field方法属于模型的连贯操作方法之一，主要目的是标识要返回或者操作的字段，可以用于查询和写入操作。
```
await DB.table('test_user').field('id,username,age').select();
```
这里使用field方法指定了查询的结果集中包含id,title,content三个字段的值。执行的SQL相当于：
```
SELECT id,username,age FROM test_user
```
可以给某个字段设置别名，例如：
```
await DB.table('test_user').field('username as name,age').select();
```
可以在field方法中直接使用函数，例如：
```
await DB.table('test_user').field('id,sum(age)').select();
```
数组方式的定义可以为某些字段定义别名，例如：
```
await DB.table('test_user').field({'id': 'id', 'username': 'name', 'age': 'aaa'}).select();
```
对于一些更复杂的字段要求，数组的优势则更加明显，例如：
```
await DB.table('test_user').field({'id': 'id', 'concat(username,"-",id)': 'truename', 'LEFT(username,3)': 'sub_name'}).select();
```
获取所有字段:
```
await DB.table('test_user').field('*').select();
```

### order
order方法属于模型的连贯操作方法之一，用于对操作的结果排序。
```
await DB.table('test_user').order('age desc,id asc').select();
```

### limit
limit方法也是模型类的连贯操作方法之一，主要用于指定查询和操作的数量，特别在分页查询的时候使用较多。
```
await DB.table('test_user').where('age','>',5).limit(2).select();
```
用于分页查询是limit方法比较常用的场合，例如：
```
await DB.table('test_user').where('age','>',5).limit(1,2).select();
await DB.table('test_user').where('age', '>', 5).limit('1,2').select();
```

### group
GROUP方法也是连贯操作方法之一，通常用于结合合计函数，根据一个或多个列对结果集进行分组 。
group方法只有一个参数，并且只能使用字符串。
```
await DB.table('test_user').group('username,age').select();
```

### having
HAVING方法也是连贯操作之一，用于配合group方法完成从分组的结果中筛选（通常是聚合条件）数据。
having方法只有一个参数，并且只能使用字符串，例如：
```
await DB.table('test_user').field('username,max(age)').group('id').having('count(age)>3').select();
```

### join
join通常有下面几种类型，不同类型的join操作会影响返回的数据结果。
* INNER JOIN: 等同于 JOIN（默认的JOIN类型）,如果表中有至少一个匹配，则返回行
* LEFT JOIN: 即使右表中没有匹配，也从左表返回所有的行
* RIGHT JOIN: 即使左表中没有匹配，也从右表返回所有的行
* FULL JOIN: 只要其中一个表中存在匹配，就返回行
JOIN方法也是连贯操作方法之一，用于根据两个或多个表中的列之间的关系，从这些表中查询数据。
```
// INNER JOIN
await DB.table('test_user a').join('test_score b','a.id = b.user_id').select();
// LEFT JOIN
await DB.table('test_user a').join('test_score b','a.id = b.user_id','LEFT').select();
await DB.table('test_user a').leftJoin('test_score b', 'a.id = b.user_id').select();
// 关联多张表
await DB.table('test_user a').join('test_score b','a.id = b.user_id','LEFT').join('test_health c','b.user_id = c.user_id','LEFT').select();
```

### distinct
DISTINCT 方法用于返回唯一不同的值 。
```
await DB.table('test_user').distinct(true).field('username').select();
```

### lock
Lock方法是用于数据库的锁机制，如果在查询或者执行操作的时候使用：
```
await DB.table('test_user').where('id', 1).lock().find();
```

### comment
COMMENT方法 用于在生成的SQL语句中添加注释内容，例如：
```
await DB.table('test_user').comment('哈哈哈哈').select();
```

### fetchSql
fetchSql用于直接返回SQL而不是执行查询，适用于任何的CURD操作方法。 例如：
```
await DB.table('test_user').fetchSql().select();
// 输出结果为
SELECT * FROM test_user
```

### force
force 方法用于数据集的强制索引操作，例如：
```
await DB.table('test_user').force('add_time').select();
```

### bind
bind方法用于手动参数绑定，大多数情况，无需进行手动绑定，系统会在查询和写入数据的时候自动使用参数绑定。
bind方法用法如下：
```
await DB.table('test_user').where("age > :age AND username = :username").bind({
     'age': 4,
     "username": 'hello'
}).select();
await DB.table('test_user').where('id', ':id').bind({"id": 4}).select();
```

## 高级查询
快捷查询方式是一种多字段相同查询条件的简化写法，可以进一步简化查询条件的写法，在多个字段之间用|分割表示OR查询，用&分割表示AND查询，可以实现下面的查询，例如：
```
await DB.table('test_user').where('username|nickname','like','%hello%').where('add_time&password','>',0).find();
```
可以进行多个条件的批量条件查询定义，例如：
```
await DB.table('test_user')
.where({
    "username": ['like', '%hello'],
    "age": ['>', 0],
})
.find();
```

## 聚合查询
在应用中我们经常会用到一些统计数据，例如当前所有（或者满足某些条件）的用户数、所有用户的最大积分、用户的平均成绩等等，
```
方法	说明
count	统计数量，参数是要统计的字段名（可选）
max	获取最大值，参数是要统计的字段名（必须）
min	获取最小值，参数是要统计的字段名（必须）
avg	获取平均值，参数是要统计的字段名（必须）
sum	获取总分，参数是要统计的字段名（必须）
```
例如：
```
await DB.table('test_user').max('age');
await DB.table('test_user').avg('age');
await DB.table('test_user').min('age');
await DB.table('test_user').sum('age');
await DB.table('test_user').count('age');
```


## 事务操作
使用事务处理的话，需要数据库引擎支持事务处理。比如 MySQL 的 MyISAM 不支持事务处理，需要使用 InnoDB 引擎。
```
let db = await DB.startTrans();
try {
    await db.table('test_user').find();
    await db.table('test_user').where('username','aaaa').delete();
    await db.commit();
}catch (e) {
    await db.rollback();
}
```




