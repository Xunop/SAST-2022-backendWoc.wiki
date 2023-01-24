# SpringBoot 整合 MyBatis 常见问题

## BindingException 绑定异常

1. 检查映射文件的路径配置与实际存储位置是否一致。

   ![image-20230125010616438](https://cos.asuka-xun.cc//blog/image-20230125010616438.png)

2. 检查 mapper 接口中的类名是否与映射文件的 `namespace` 值相同。

   ![image-20230125010723423](https://cos.asuka-xun.cc//blog/image-20230125010723423.png)

## BadSqlGrammarException 错误的sql语句

这个问题肯定就是数据库或者映射文件的问题，检查**数据库的表**和你的 SQL 语句是否正确。

