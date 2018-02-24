-- ------------------------------------
-- Database `hulahoop`
-- ------------------------------------
CREATE DATABASE IF NOT EXISTS `hulahoop` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

-- ------------------------------------
-- Table structure for `users`
-- ------------------------------------
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(20) NOT NULL,
  `password` varchar(50) NOT NULL COMMENT '密码MD5加密',
  `phone` varchar(20) NOT NULL,
  `role` int(1) DEFAULT '0' COMMENT '角色,0:用户,1:管理员',
  `create_time` datetime NOT NULL COMMENT '创建时间',
  `update_time` datetime NOT NULL COMMENT '最后一次更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`),
  UNIQUE KEY `phone` (`phone`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `strategies`
-- ------------------------------------
CREATE TABLE `strategies` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  `name` varchar(20) NOT NULL,
  `tag` varchar(20) NOT NULL COMMENT '这篇攻略的省份,时长',
  `content` text NOT NULL,
  `main_img` varchar(500) DEFAULT NULL COMMENT '攻略主图在服务器上的路径',
  `sub_img` text COMMENT '子图片在服务器上的路径,json',
  `for_num` int(4) DEFAULT '0' COMMENT '攻略的支持数',
  `collect_num` int(4) DEFAULT '0' COMMENT '攻略的收藏数',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `user_strategy`
-- ------------------------------------
CREATE TABLE `user_strategy` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `strategy_id` int(11) NOT NULL COMMENT 'strategies.id',
  `province_id` int(11) NOT NULL COMMENT 'provinces.id',
  `user_id` int(11) NOT NULL COMMENT 'users.id',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ------------------------------------
-- Table structure for `provinces`
-- ------------------------------------
CREATE TABLE `provinces` (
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
-- Records of `provinces`
-- ------------------------------------
INSERT INTO provinces(name)
VALUES ('安徽'),('澳门'),('北京'),('重庆'),('福建'),('吉林'),('江苏'),('江西'),('海南'),('河北'),('河南'),('黑龙江'),
('湖北'),('湖南'),('甘肃'),('广东'),('广西'),('贵州'),('辽宁'),('南海诸岛'),('内蒙古'),('宁夏'),('青海'),('山东'),('山西'),
('陕西'),('上海'),('四川'),('台湾'),('天津'),('西藏'),('香港'),('新疆'),('云南'),('浙江');

-- ------------------------------------
-- Records of `comments`
-- ------------------------------------
INSERT INTO comments(user_id, content, level, parent, sequence, create_time)
VALUES ('今天是几号呀', '1', '0', 1, 1, '2017-12-15 11:11:11'), ('16号', '2.2', '2', 2, 3, '2017-12-15 11:11:13'),
('嘿嘿', '2.1.1', '2.1', 1, 3, '2017-12-15 11:11:13'), ('哈哈', '1.1.1', '1.1', 1, 3, '2017-12-15 11:11:13'),
('造了', '2.1.2', '2.1', 2, 1, '2017-12-15 11:11:12'), ('好嘞', '1.1.2', '1.1', 2, 1, '2017-12-15 11:11:12'),
('12.15', '1.2', '1', 2, 3, '2017-12-15 11:11:13'), ('明天是几号啊', '2', '0', 2, 1, '2017-12-15 11:11:11'),
('12.16', '2.1', '2', 1, 2, '2017-12-15 11:11:12'), ('不造啊', '1.3', '1', 3, 4, '2017-12-15 11:11:14'),
('15号', '1.1', '1', 1, 2, '2017-12-15 11:11:12'), ('emmmm', '2.3', '2', 3, 4, '2017-12-15 11:11:14'),
('hhhh不告诉你', '1.4', '1', 4, 5, '2017-12-15 14:50:02');

-- ------------------------------------
-- Records of `user_strategy`
-- ------------------------------------
INSERT INTO user_strategy(strategy_id, province_id, user_id)
VALUES(1,1,1),(2,23,1),(3,1,1),(4,1,1),(5,18,1),(6,2,1),(7,1,2),(8,8,1),(9,20,1),(10,35,1),(11,12,1),(12,35,1),
(13,35,1),(14,1,2),(15,34,2),(16,27,1),(17,23,1),(18,8,1),(19,7,2),(20,8,1),(21,1,1),(22,5,1),(23,1,1),(24,1,1),
(25,1,2),(26,15,1),(27,27,1),(28,1,1),(29,27,1),(30,35,1),(31,9,2),(32,23,1),(33,1,1),(34,6,1),(35,23,1),(36,4,1),
(37,1,1),(38,11,2),(39,23,1),(40,23,1),(41,15,1),(42,27,1),(43,1,1),(44,23,1),(45,12,1),(46,8,1),(47,3,1),(48,1,1),
(49,2,1),(50,18,1),(51,23,1),(52,1,1),(53,8,1),(54,1,1),(55,4,1),(56,8,1),(57,8,1),(58,1,1),(59,8,1),(60,1,1);