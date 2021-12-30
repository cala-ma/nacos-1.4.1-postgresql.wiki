
目录

一、拉取源码

二、修改配置文件

三、引入postgre驱动

1.修改pom

2.修改驱动加载相关类

四、修改配置相关类

五、修改SQL

七、PostgreSQL脚本

 八、修改后的源码打包

九、源码编译的过程中如果报错

十、本地启动源码

1、初始化数据源

项目使用 Nacos 作为注册中心和配置中心，要求使用 PostgreSQL，Nacos 官方仅支持 MySQL，需要对源码进行修改。

一、拉取源码
到nacos官网拉取对应版本的源码，我这里使用的1.4.1版本
https://github.com/alibaba/nacos/releases/tag/1.4.1

二、修改配置文件
修改console模块中的application.properties配置文件

代码如下（示例）：

`
#*************** postgresql数据库的支持 ***************#
spring.datasource.platform=postgresql
db.num=1
db.url.0=jdbc:postgresql://127.0.0.1:5432/nacos_config
db.user.0=postgres
db.password.0=postgres
#*************** postgresql数据库的支持 ***************#
`
三、引入postgre驱动
1.修改pom
nacos-all中添加依赖

<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.2.14</version>
</dependency>
1.
2.
3.
4.
5.
naming模块中添加依赖：

<dependency>
    <groupId>org.postgresql</groupId>
     <artifactId>postgresql</artifactId>
 </dependency>
1.
2.
3.
4.
config模块中添加依赖：

<dependency>
    <groupId>org.postgresql</groupId>
     <artifactId>postgresql</artifactId>
</dependency>
1.
2.
3.
4.
2.修改驱动加载相关类
ExternalDataSourceProperties.java

poolProperties.setDriverClassName(JDBC_DRIVER_NAME);
//修改为postgresql加载
String driverClassName = JDBC_DRIVER_NAME;
if("postgresql".equals(EnvUtil.getProperty("spring.datasource.platform"))){
	driverClassName = "org.postgresql.Driver";
}
poolProperties.setDriverClassName(driverClassName);
1.
2.
3.
4.
5.
6.
7.
四、修改配置相关类
PropertyUtil.java

// External data sources are used by default in cluster mode
setUseExternalDB("mysql".equalsIgnoreCase(getString("spring.datasource.platform", "")));
// 修改为支持postgresql
String platfrom = getString("spring.datasource.platform", "");
setUseExternalDB("mysql".equalsIgnoreCase(platfrom) || "postgresql".equalsIgnoreCase(platfrom));
1.
2.
3.
4.
5.
StartingApplicationListener.java

boolean useExternalStorage = ("mysql".equalsIgnoreCase(env.getProperty("spring.datasource.platform", "")));
// 修改为支持postgresql
String platform = env.getProperty("spring.datasource.platform", "");
boolean useExternalStorage = ("mysql".equalsIgnoreCase(platform) || "postgresql".equalsIgnoreCase(platform));
1.
2.
3.
4.
五、修改SQL
修改获取返回主键ID，GroupCapacityPersistService.java、TenantCapacityPersistService.java、ExternalStoragePersistServiceImpl.java

PreparedStatement ps = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
// 修改为支持postgresql
PreparedStatement ps = connection.prepareStatement(sql, new String[]{"id"});
1.
2.
3.
ExternalStoragePaginationHelperImpl.java

selectSql = sqlFetchRows + " limit " + startRow + "," + pageSize;
// 修改为支持postgresql
selectSql = sqlFetchRows + " limit " + pageSize + " offset " + startRow;
1.
2.
3.
修改角色模糊查询ExternalRolePersistServiceImpl.java

@Override
public List<String> findRolesLikeRoleName(String role) {
    String sql = "SELECT role FROM roles WHERE role like '%" + role + "%'";
    List<String> users = this.jt.queryForList(sql, null, String.class);
    return users;
}
1.
2.
3.
4.
5.
6.
修改用户模糊查询ExternalUserPersistServiceImpl.java

@Override
public List<String> findUserLikeUsername(String username) {
    String sql = "SELECT username FROM users WHERE username like '%" + username + "%'";
    List<String> users = this.jt.queryForList(sql, null, String.class);
    return users;
}
1.
2.
3.
4.
5.
6.
六、利用工具全局搜索，将所有limit ?,? 替换为 offset ? limit ?

String sqlFetchRows = " SELECT t.id,data_id,group_id,tenant_id,app_name,content,md5 "
        + " FROM (  SELECT id FROM config_info WHERE tenant_id like ? ORDER BY id offset ? limit ? )"
        + " g, config_info t  WHERE g.id = t.id ";
1.
2.
3.
七、PostgreSQL脚本
数据库创建nacos_config库，并执行sql脚本。
放到文章最后！！！！！！！！！！！

注意修改sql的时候，千万别修改到 EmbeddedStoragePersistServiceImpl 类中的sql。

 八、修改后的源码打包
mvn -Prelease-nacos -Dmaven.test.skip=true -Dpmd.skip=true -Dcheckstyle.skip=true -Drat.skip=true clean install -U  

执行该命名，直接打包会有很多报错的地方。

九、源码编译的过程中如果报错
安装一个protobuf的插件

十、本地启动源码
-----------------------------------
©著作权归作者所有：来自51CTO博客作者*黑桃~A*#丨的原创作品，请联系作者获取转载授权，否则将追究法律责任
nacos用postgres持久化，源码打包，安装，部署
https://blog.51cto.com/u_15257216/3019791