<div>
# Nginx Vhost

```
server {
        listen   127.0.0.1:80;
        server_name githublog.lo githublog.sinaapp.com *.githublog.sinaapp.com;
        root /data1/github/githublog/;
    
        charset utf8;

        if ($uri ~ "^/static/(js|css)/") {
                rewrite ^/static/(?:js|css)/(.+\.[^.]+) /index.php/minify/show?$args&g=$1 last;                                                
        }   
        if ($uri !~ "^/(?:crossdomain\.xml|favicon\.ico|xhprof_httml/.*|static/.*|robots\.txt)$") {
                rewrite ^/(.*) /index.php/$1 last;
        }   

        location ~ ^/index.php/ {
            fastcgi_pass   127.0.0.1:9000;    
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }       

}
```

# MySQL Data
```sql
CREATE TABLE IF NOT EXISTS `gb_article` (
  `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `uid` int(10) UNSIGNED NOT NULL COMMENT '作者UID',
  `category_id` int(10) UNSIGNED NOT NULL COMMENT '分类ID',
  `title` varchar(128) NOT NULL DEFAULT '' COMMENT '标题',
  `content` text NOT NULL COMMENT '内容',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '0.未发布，1.已发布',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `publish_time` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '发布时间',
  PRIMARY KEY (`id`),
  KEY `uid` (`uid`),
  KEY `category_id` (`category_id`,`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='文章内容';

CREATE TABLE IF NOT EXISTS `gb_blog` (
  `uid` int(10) UNSIGNED NOT NULL COMMENT '用户UID',
  `data` text NOT NULL COMMENT '内容',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`uid`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='博客信息表';

CREATE TABLE IF NOT EXISTS `gb_category` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `uid` int(10) UNSIGNED NOT NULL COMMENT '所有者UID',
  `name` varchar(32) NOT NULL DEFAULT '' COMMENT '分类名称',
  `alias` varchar(32) NOT NULL DEFAULT '' COMMENT '英文别名',
  `sort` smallint(6) NOT NULL DEFAULT '0' COMMENT '排序',
  PRIMARY KEY (`id`),
  UNIQUE KEY `unq_uid_alias` (`uid`,`alias`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='分类表';

INSERT INTO `gb_category` (`id`, `uid`, `name`, `alias`, `sort`) VALUES
(1, 0, '默认分类', 'default', 0);

CREATE TABLE IF NOT EXISTS `gb_config` (
  `k` varchar(64) NOT NULL COMMENT '配置名称',
  `v` text NOT NULL COMMENT '配置值',
  PRIMARY KEY (`k`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='配置信息表';

CREATE TABLE IF NOT EXISTS `gb_counter_article` (
  `uid` int(10) UNSIGNED NOT NULL COMMENT '用户ID',
  `category_id` int(10) UNSIGNED NOT NULL COMMENT '分类ID',
  `total_number` mediumint(8) UNSIGNED NOT NULL DEFAULT '0' COMMENT '计数',
  PRIMARY KEY (`uid`,`category_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='文章计数器';

CREATE TABLE IF NOT EXISTS `gb_theme_main` (
  `id` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '模板ID',
  `alias_id` mediumint(8) UNSIGNED NOT NULL DEFAULT '0' COMMENT '关联模板ID',
  `name` varchar(16) NOT NULL COMMENT '模板名称',
  `user_id` int(10) UNSIGNED NOT NULL COMMENT '模板作者',
  `pic` varchar(128) NOT NULL DEFAULT '' COMMENT '模板截图',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `unq_user_name` (`user_id`,`name`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='模板表';

INSERT INTO `gb_theme_main` (`id`, `alias_id`, `name`, `user_id`, `pic`, `create_time`) VALUES
(1, 0, '默认模板', 0, '', '2015-11-08 05:16:48');

CREATE TABLE IF NOT EXISTS `gb_theme_resource` (
  `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `tpl_id` mediumint(8) UNSIGNED NOT NULL COMMENT '模板ID',
  `resource_name` varchar(32) NOT NULL COMMENT '资源名称',
  `content` text NOT NULL COMMENT '模板内容',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `unq_tpl_id_resource_name` (`tpl_id`,`resource_name`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='博客模板资源';

CREATE TABLE IF NOT EXISTS `gb_user` (
  `id` int(10) UNSIGNED NOT NULL COMMENT 'GITHUB用户UID',
  `github_access_token` varchar(255) NOT NULL DEFAULT '' COMMENT 'GITHUB的授权AccessToken',
  `metadata` text NOT NULL COMMENT '元数据',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '用户注册时间',
  `login_time` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '用户登录境',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='用户数据表';

CREATE TABLE `gb_publish_task` (
  `uid` int(10) UNSIGNED NOT NULL COMMENT '用户UID',
  `type` tinyint(4) NOT NULL COMMENT '发布类别',
  `metadata` text NOT NULL COMMENT '元数据',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='发布管理';
ALTER TABLE `gb_publish_task`
  ADD PRIMARY KEY (`uid`);
```

# MySQL Insert Data
```sql
INSERT INTO `gb_config` (`k`, `v`) VALUES ('github_client_id', '$your_github_clientid'), ('github_client_secret', '$your_github_client_secret');
INSERT INTO `gb_theme_resource` (`id`, `tpl_id`, `resource_name`, `content`, `update_time`) VALUES
(1, 1, 'article', '<h1><!--{$article.title}--></h1>\r\n<div><!--{$article.content}--></div>\r\n<div><!--{$article.create_time}--></div>', '2015-11-09 13:43:23'),
(2, 1, 'category', '<ul>\r\n<!--{foreach from=$categorys item=value}-->\r\n<li><a href="/category/<!--{$value.alias|escape}-->.html"><!--{$value.name}--></a></li>\r\n<!--{/foreach}-->\r\n</ul>', '2015-11-14 14:53:47');
```