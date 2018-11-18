RBAC：
2.1、用户表
DROP TABLE IF EXISTS `t_user`;
CREATE TABLE `t_user` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   login_name varchar(50) NOT NULL DEFAULT COMMENT '登陆名',
   login_type tinyint(4)  NOT NULL DEFAULT 0 COMMENT '登陆类型',
   password varchar(50)  NOT NULL DEFAULT '' COMMENT '登陆密码',
   salt varchar(50)  NOT NULL DEFAULT '' COMMENT '盐',
   status   tinyint(2) default 1 comment '账户状态(2:冻结 1:启用；0:禁用)',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='用户表';


2.2、角色表
DROP TABLE IF EXISTS `t_role`;
CREATE TABLE `t_role` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   application_id bigint(20) NOT NULL COMMENT '应用ID',
   role_name varchar(50) NOT NULL DEFAULT COMMENT '角色名',
   status    tinyint(1) default 1 comment '状态(1:启用；0:禁用)',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='角色表';


2.3、权限表
DROP TABLE IF EXISTS `t_privilege`;
CREATE TABLE `t_privilege` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   application_id bigint(20) NOT NULL COMMENT '应用ID',
   resource_id bigint(20) NOT NULL COMMENT '资源类型ID',
   code varchar(50) NOT NULL COMMENT '权限编码',
   desc varchar(50) NOT NULL DEFAULT COMMENT '权限描述',
   status    tinyint(1) default 1 comment '状态(1:启用；0:禁用)',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='权限表';


2.4、用户角色（关系）表
DROP TABLE IF EXISTS `t_user_role_rel`;
CREATE TABLE `t_privilege` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   user_id bigint(20) NOT NULL COMMENT '用户ID',
   application_id bigint(20) NOT NULL COMMENT '应用ID',
   role_id bigint(20) NOT NULL COMMENT '角色ID',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='用户角色（关系)';


2.5、角色权限（关系）表
DROP TABLE IF EXISTS `t_role_privilege_rel`;
CREATE TABLE `t_role_privilege_rel` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   role_id bigint(20) NOT NULL COMMENT '角色ID',
   privilege_id bigint(20) NOT NULL COMMENT '权限ID',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='角色权限（关系）表';


2.6、应用系统表
DROP TABLE IF EXISTS `t_application`;
CREATE TABLE `t_application` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   code varchar(50) NOT NULL COMMENT '应用编码',
   name varchar(50) NOT NULL COMMENT '应用名称',
   desc varchar(200) NOT NULL COMMENT '说明',
   status    tinyint(1) default 1 comment '状态(1:启用；0:禁用)',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='系统应用表';


2.7、资源类型表
DROP TABLE IF EXISTS `t_resource`;
CREATE TABLE `t_resource` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   code varchar(50) NOT NULL COMMENT '资源类型编码',
   name varchar(50) NOT NULL COMMENT '资源类型名称',
   desc varchar(200) NOT NULL COMMENT '说明',
   status    tinyint(1) default 1 comment '状态(1:启用；0:禁用)',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='资源类型表';


2.7、菜单表
DROP TABLE IF EXISTS `t_menu`;
CREATE TABLE `t_resource` (
   id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
   application_id bigint(20) NOT NULL COMMENT '应用ID',
   code varchar(50) NOT NULL COMMENT '资源类型编码',
   name varchar(50) NOT NULL COMMENT '资源类型名称',
   leaf     tinyint(1) default 0 comment '叶子结点(1:是；0:否)',
   status   tinyint(1) default 1 comment '状态(1:启用；0:禁用)',
   control  tinyint(1) default 0 comment '权限控制(1:是；0:否)',
   desc varchar(200) NOT NULL COMMENT '说明',
   is_deleted   tinyint(1) default 0 comment '是否删除(1:是；0:否)',
   create_time  datetime not null default current_timestamp comment '创建时间',
   update_time  datetime not null default current_timestamp on update current_timestamp comment'修改时间',
   remark       varchar(50) default '' comment '备注',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_login_name` (`login_name`),
  KEY `k_login_type` (`login_type`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='资源类型表';

