# Database Schema
```sql
# ************************************************************
# Sequel Pro SQL dump
# Version 5446
#
# https://www.sequelpro.com/
# https://github.com/sequelpro/sequelpro
#
# Host: 139.9.217.28 (MySQL 5.7.31)
# Database: hospital
# Generation Time: 2021-03-13 13:06:31 +0000
# ************************************************************


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;
SET NAMES utf8mb4;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;


# Dump of table adm
# ------------------------------------------------------------

DROP TABLE IF EXISTS `adm`;

CREATE TABLE `adm` (
  `adm_id` int(11) NOT NULL AUTO_INCREMENT COMMENT '管理员唯一id',
  `password` varchar(255) DEFAULT NULL COMMENT '必须要有，无论什么登陆方式，md5加盐加密',
  `adm_name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`adm_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table case
# ------------------------------------------------------------

DROP TABLE IF EXISTS `case`;

CREATE TABLE `case` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) DEFAULT NULL,
  `inspection` varchar(255) DEFAULT NULL,
  `diagnosis` varchar(255) DEFAULT NULL,
  `treatment` varchar(255) DEFAULT NULL,
  `create_time` datetime DEFAULT NULL,
  `update_time` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4;



# Dump of table character
# ------------------------------------------------------------

DROP TABLE IF EXISTS `character`;

CREATE TABLE `character` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(20) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `idcharacter_UNIQUE` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4;



# Dump of table department
# ------------------------------------------------------------

DROP TABLE IF EXISTS `department`;

CREATE TABLE `department` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `pos1_x` int(11) NOT NULL,
  `pos1_y` int(11) NOT NULL,
  `pos2_x` int(11) NOT NULL,
  `pos2_y` int(11) NOT NULL,
  `principal` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `principal_idx` (`principal`),
  CONSTRAINT `principal` FOREIGN KEY (`principal`) REFERENCES `character` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table disease
# ------------------------------------------------------------

DROP TABLE IF EXISTS `disease`;

CREATE TABLE `disease` (
  `disease_id` int(11) NOT NULL,
  `name` varchar(50) DEFAULT NULL,
  `parent` int(11) DEFAULT NULL,
  PRIMARY KEY (`disease_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table equipment
# ------------------------------------------------------------

DROP TABLE IF EXISTS `equipment`;

CREATE TABLE `equipment` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `message` varchar(500) DEFAULT NULL,
  `pos_x` int(11) NOT NULL,
  `pos_y` int(11) NOT NULL,
  `department_id` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `equipment_id_UNIQUE` (`id`),
  KEY `department_id_idx` (`department_id`),
  CONSTRAINT `department_id` FOREIGN KEY (`department_id`) REFERENCES `department` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table exam
# ------------------------------------------------------------

DROP TABLE IF EXISTS `exam`;

CREATE TABLE `exam` (
  `exam_id` int(11) NOT NULL AUTO_INCREMENT,
  `paper_id` int(11) NOT NULL,
  `exam_name` varchar(64) NOT NULL DEFAULT '',
  `creator_id` int(11) NOT NULL,
  `start_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`exam_id`),
  KEY `paper_id` (`paper_id`),
  KEY `creator_id` (`creator_id`),
  CONSTRAINT `exam_ibfk_1` FOREIGN KEY (`paper_id`) REFERENCES `paper` (`paper_id`),
  CONSTRAINT `exam_ibfk_2` FOREIGN KEY (`creator_id`) REFERENCES `adm` (`adm_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table exam_score
# ------------------------------------------------------------

DROP TABLE IF EXISTS `exam_score`;

CREATE TABLE `exam_score` (
  `exam_id` int(11) NOT NULL,
  `usr_id` int(11) NOT NULL,
  `score` int(11) NOT NULL,
  PRIMARY KEY (`exam_id`,`usr_id`),
  KEY `usr_id` (`usr_id`),
  CONSTRAINT `exam_score_ibfk_1` FOREIGN KEY (`exam_id`) REFERENCES `exam` (`exam_id`),
  CONSTRAINT `exam_score_ibfk_2` FOREIGN KEY (`usr_id`) REFERENCES `usr_normal` (`usr_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table medicine
# ------------------------------------------------------------

DROP TABLE IF EXISTS `medicine`;

CREATE TABLE `medicine` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `message` varchar(500) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `id_UNIQUE` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table paper
# ------------------------------------------------------------

DROP TABLE IF EXISTS `paper`;

CREATE TABLE `paper` (
  `paper_id` int(11) NOT NULL AUTO_INCREMENT,
  `paper_name` varchar(64) NOT NULL DEFAULT '',
  `adm_id` int(11) NOT NULL,
  `is_deleted` tinyint(1) NOT NULL,
  `duration` int(11) NOT NULL,
  `paper_created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `paper_updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`paper_id`),
  KEY `adm_id` (`adm_id`),
  CONSTRAINT `paper_ibfk_1` FOREIGN KEY (`adm_id`) REFERENCES `adm` (`adm_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table process
# ------------------------------------------------------------

DROP TABLE IF EXISTS `process`;

CREATE TABLE `process` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(80) DEFAULT NULL,
  `department_id` int(11) NOT NULL,
  `character_id` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `id_UNIQUE` (`id`),
  KEY `character_id_idx` (`character_id`),
  CONSTRAINT `character_id` FOREIGN KEY (`character_id`) REFERENCES `character` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table question
# ------------------------------------------------------------

DROP TABLE IF EXISTS `question`;

CREATE TABLE `question` (
  `question_id` int(11) NOT NULL AUTO_INCREMENT,
  `adm_id` int(11) NOT NULL,
  `is_deleted` tinyint(1) NOT NULL DEFAULT '0',
  `disease_id` int(11) NOT NULL,
  `stem` varchar(256) NOT NULL DEFAULT '',
  `option` varchar(256) NOT NULL DEFAULT '',
  `answer` varchar(4) NOT NULL DEFAULT '',
  `question_created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `question_updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`question_id`),
  KEY `disease_id` (`disease_id`),
  KEY `adm_id` (`adm_id`),
  CONSTRAINT `question_ibfk_1` FOREIGN KEY (`disease_id`) REFERENCES `disease` (`disease_id`),
  CONSTRAINT `question_ibfk_2` FOREIGN KEY (`adm_id`) REFERENCES `adm` (`adm_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table question_score
# ------------------------------------------------------------

DROP TABLE IF EXISTS `question_score`;

CREATE TABLE `question_score` (
  `paper_id` int(11) NOT NULL,
  `question_id` int(11) NOT NULL,
  `score` int(11) NOT NULL,
  PRIMARY KEY (`question_id`,`paper_id`),
  KEY `paper_id` (`paper_id`),
  CONSTRAINT `question_score_ibfk_1` FOREIGN KEY (`paper_id`) REFERENCES `paper` (`paper_id`),
  CONSTRAINT `question_score_ibfk_2` FOREIGN KEY (`question_id`) REFERENCES `question` (`question_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table step
# ------------------------------------------------------------

DROP TABLE IF EXISTS `step`;

CREATE TABLE `step` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) NOT NULL,
  `message` varchar(500) NOT NULL,
  `picture` varchar(500) DEFAULT NULL,
  `video` varchar(100) DEFAULT NULL,
  `process_id` int(11) NOT NULL,
  `order` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `id_UNIQUE` (`id`),
  KEY `process_id_idx` (`process_id`),
  CONSTRAINT `process_id` FOREIGN KEY (`process_id`) REFERENCES `process` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table usr_normal
# ------------------------------------------------------------

DROP TABLE IF EXISTS `usr_normal`;

CREATE TABLE `usr_normal` (
  `usr_id` int(11) NOT NULL AUTO_INCREMENT COMMENT '用户唯一id',
  `status` varchar(255) DEFAULT NULL COMMENT '0 未激活或已经被禁用；1 可用状态, code就存redis',
  `password` varchar(255) DEFAULT NULL COMMENT '必须有，无论什么登陆方式，md5加盐加密，或者就一直三方登录吧',
  `user_mail` varchar(255) DEFAULT NULL,
  `user_name` varchar(255) DEFAULT NULL,
  `uuid` varchar(255) DEFAULT NULL COMMENT '第三方平台用户id',
  `source` varchar(255) DEFAULT NULL COMMENT '来源',
  PRIMARY KEY (`usr_id`),
  KEY `source_uuid` (`source`,`uuid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;




/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;
/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```