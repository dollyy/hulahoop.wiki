-- ------------------------------------
-- Database `hulahoop`
-- ------------------------------------
CREATE DATABASE IF NOT EXISTS `hulahoop` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS strategies;
DROP TABLE IF EXISTS user_strategy;
DROP TABLE IF EXISTS cities;
DROP TABLE IF EXISTS comments;
DROP TABLE IF EXISTS help_info;
DROP TABLE IF EXISTS resource_info;

-- ------------------------------------
-- Table structure for `users`
-- ------------------------------------
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(20) NOT NULL,
  `password` varchar(50) NOT NULL COMMENT '密码加密',
  `avatar` varchar(100) DEFAULT NULL COMMENT '用户头像',
  `phone` varchar(20) NOT NULL,
  `role` int(1) DEFAULT '0' COMMENT '角色,0:用户,1:管理员',
  `bio` varchar(50) DEFAULT NULL COMMENT '个人简介',
  `gender` varchar(10) DEFAULT NULL COMMENT '性别',
  `city` varchar(10) DEFAULT NULL COMMENT '城市',
  `create_time` datetime NOT NULL COMMENT '创建时间',
  `update_time` datetime NOT NULL COMMENT '最后一次更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

SHOW CREATE TABLE users;
-- ------------------------------------
-- Table structure for `strategies`
-- ------------------------------------
CREATE TABLE `strategies` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  `name` varchar(20) NOT NULL,
  `city_id` int(11) NOT NULL COMMENT '省份',
  `duration` varchar(10) NOT NULL COMMENT '时长',
  `content` text NOT NULL,
  `main_img` varchar(500) DEFAULT NULL COMMENT '攻略主图在服务器上的路径',
  `sub_img` text COMMENT '子图片在服务器上的路径,json',
  `for_num` int(4) DEFAULT '0' COMMENT '攻略的支持数',
  `collect_num` int(4) DEFAULT '0' COMMENT '攻略的收藏数',
  `create_time` datetime NOT NULL COMMENT '创建时间',
  `update_time` datetime NOT NULL COMMENT '最后一次更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

SHOW CREATE TABLE strategies;

-- ------------------------------------
-- Table structure for `user_strategy`
-- ------------------------------------
CREATE TABLE `user_strategy` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `strategy_id` int(11) NOT NULL COMMENT 'strategies.id',
  `city_id` int(11) NOT NULL COMMENT 'cities.id',
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `cities`
-- ------------------------------------
CREATE TABLE `cities` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(30) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- Table structure for `comments`
CREATE TABLE `comments` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  `content` varchar(200) NOT NULL COMMENT '评论内容',
  `level` varchar(50) NOT NULL COMMENT '标识唯一评论,值为parent.sequence',
  `parent` varchar(50) NOT NULL COMMENT '这条评论是哪条评论的回复,值为父评论的level',
  `sequence` int(11) NOT NULL COMMENT '同等级评论中的顺序',
  `create_time` datetime NOT NULL COMMENT '评论提交的时间',
  `for_num` int(4) DEFAULT '0' COMMENT '评论的支持数',
  `against_num` int(4) DEFAULT '0' COMMENT '评论的反对数',
  PRIMARY KEY (`id`),
  UNIQUE KEY `level` (`level`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `help_info`
-- ------------------------------------
CREATE TABLE `help_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(10) NOT NULL COMMENT '帮助信息的标题',
  `content` text NOT NULL,
  `create_time` datetime NOT NULL COMMENT '创建时间',
  `update_time` datetime NOT NULL COMMENT '最后一次更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `title` (`title`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `resource_info`
-- ------------------------------------
CREATE TABLE `resource_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(10) NOT NULL COMMENT '资源的名称',
  `path` varchar(50) NOT NULL COMMENT '资源在服务器上的路径',
  `status` int(1) DEFAULT '1' COMMENT '资源的状态,0:弃用,1:使用',
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  UNIQUE KEY `path` (`path`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `feedback_info`
-- ------------------------------------
CREATE TABLE `feedback_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  `title` varchar(20) NOT NULL COMMENT '反馈信息的题目',
  `content` varchar(500) NOT NULL COMMENT '反馈信息的内容',
  `level` varchar(50) NOT NULL COMMENT '标识唯一反馈信息,值为parent.sequence',
  `parent` varchar(50) NOT NULL COMMENT '这条反馈信息是哪条反馈信息的回复,值为第一条反馈信息的level',
  `sequence` int(11) NOT NULL COMMENT '同等级反馈信息中的顺序',
  `create_time` datetime NOT NULL COMMENT '创建时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8;