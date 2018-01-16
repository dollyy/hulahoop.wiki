### /* database hulahoop */
CREATE DATABASE IF NOT EXISTS `hulahoop` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

### /* 1.comment table */
CREATE TABLE `comment` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `content` varchar(200) NOT NULL COMMENT '评论内容',
  `level` varchar(50) NOT NULL COMMENT '标识唯一评论,值为parent.seq',
  `parent` varchar(50) NOT NULL COMMENT '这条评论是哪条评论的回复,值为父评论的level',
  `seq` int(11) NOT NULL COMMENT '同等级评论中的顺序',
  `uid` int(11) NOT NULL COMMENT '评论的用户id',
  `time` datetime NOT NULL COMMENT '评论提交的时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=utf8

/* comment value */
INSERT INTO `comment` VALUES (1,'今天是几号呀','1','0',1,1,'2017-12-15 11:11:11'),(2,'16号','2.2','2',2,3,'2017-12-15 11:11:13'),(3,'嘿嘿','2.1.1','2.1',1,3,'2017-12-15 11:11:13'),(4,'哈哈','1.1.1','1.1',1,3,'2017-12-15 11:11:13'),(5,'造了','2.1.2','2.1',2,1,'2017-12-15 11:11:12'),(6,'好嘞','1.1.2','1.1',2,1,'2017-12-15 11:11:12'),(7,'12.15','1.2','1',2,3,'2017-12-15 11:11:13'),(8,'明天是几号啊','2','0',2,1,'2017-12-15 11:11:11'),(9,'12.16','2.1','2',1,2,'2017-12-15 11:11:12'),(10,'不造啊','1.3','1',3,4,'2017-12-15 11:11:14'),(11,'15号','1.1','1',1,2,'2017-12-15 11:11:12'),(12,'emmmm','2.3','2',3,4,'2017-12-15 11:11:14'),(14,'hhhh不告诉你','1.4','1',4,5,'2017-12-15 14:50:02');

### /* 2.province table */
CREATE TABLE `province` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(30) NOT NULL COMMENT '省份名称',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=36 DEFAULT CHARSET=utf8
/* province value */
INSERT INTO province(name)
VALUES ('安徽'),('澳门'),('北京'),('重庆'),('福建'),('吉林'),('江苏'),('江西'),('海南'),('河北'),('河南'),('黑龙江'),
('湖北'),('湖南'),('甘肃'),('广东'),('广西'),('贵州'),('辽宁'),('南海诸岛'),('内蒙古'),('宁夏'),('青海'),('山东'),('山西'),
('陕西'),('上海'),('四川'),('台湾'),('天津'),('西藏'),('香港'),('新疆'),('云南'),('浙江');


### /* 3.user_strategy table */
CREATE TABLE `user_strategy` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `strategy_id` int(11) NOT NULL COMMENT '攻略id',
  `province_id` int(11) NOT NULL COMMENT '省份id',
  `user_id` int(11) NOT NULL COMMENT '用户id',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=13 DEFAULT CHARSET=utf8
INSERT INTO user_strategy(strategy_id, province_id, user_id)
VALUES(1,1,1),(2,23,1),(3,1,1),(4,1,1),(5,18,1),(6,2,1),(7,1,2),(8,8,1),(9,20,1),(10,35,1),(11,12,1),(12,35,1),
(13,35,1),(14,1,2),(15,34,2),(16,27,1),(17,23,1),(18,8,1),(19,7,2),(20,8,1),(21,1,1),(22,5,1),(23,1,1),(24,1,1),
(25,1,2),(26,15,1),(27,27,1),(28,1,1),(29,27,1),(30,35,1),(31,9,2),(32,23,1),(33,1,1),(34,6,1),(35,23,1),(36,4,1),
(37,1,1),(38,11,2),(39,23,1),(40,23,1),(41,15,1),(42,27,1),(43,1,1),(44,23,1),(45,12,1),(46,8,1),(47,3,1),(48,1,1),
(49,2,1),(50,18,1),(51,23,1),(52,1,1),(53,8,1),(54,1,1),(55,4,1),(56,8,1),(57,8,1),(58,1,1),(59,8,1),(60,1,1);

### 1.查看用户各个省份攻略的个数：
List<List<Integer>> container=new ArrayList<List<Integer>>();
List<Integer> values;
List<UserStrategyVO> list=userDao.listUser(1);
for(UserStrategyVO userStrategy : list){
    values=new ArrayList<Integer>();
    values.add(userStrategy.getProvinceId());
    values.add(userStrategy.getCount());
    container.add(values);
}
userDao.listUser(1):SELECT province_id,count(*) count FROM user_strategy WHERE user_id=#{userId} GROUP BY province_id