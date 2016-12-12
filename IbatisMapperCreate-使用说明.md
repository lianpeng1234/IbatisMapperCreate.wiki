Welcome to the IbatisMapperCreate wiki!

IbatisMapperCreate开源工具是根据表结构自动生成ibatis XML文件，表结构对应的实体类java文件，DAO接口java文件，service接口java文件，service接口实现类ava文件，加快开发效率。

# 依赖包
* mysql-connector-java-5.1.29.jar
* freemarker-2.3.18.jar
* fastjson-1.1.41.jar
* commons-lang3-3.3.2.jar

# 功能说明
* 1. select 根据where条件查询数据，模糊查询数据，根据主键，索引（如果你的表结构有索引）查询数据，group by 分组，order by 正序排序、倒序排序，分页功能。
* 2. update 根据where条件更新数据，根据主键，索引（如果你的表结构有索引）更新数据。
* 3. delete 根据where条件删除数据，根据主键，索引（如果你的表结构有索引）删除数据。
* 4. insert 插入数据。
* 5. 支持 是否需要生成ibatis动态sql。
   不勾选 “生成ibatis动态sql”，生成的sql语句只报错，insert 插入数据，select 根据主键，索引（如果你的表结构有索引）查询数据。
   勾选，则生成 前面4条的说明的所有sql。

# 运行代码
运行 com.lp.window.MainWindow 类中的 main 方法