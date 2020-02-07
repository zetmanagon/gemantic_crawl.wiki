# 依赖服务
## crawl-db-service 种子及爬虫信息库读取服务
代码：gemantic_crawl/crawls/crawl_commons/repository/seed.py
  
## crawl-operator  爬虫执行结束后统计服务
代码：gemantic_crawl/crawls/crawl_commons/repository/seed.py

## file-download-service  保存网页图片文件信息服务
代码：gemantic_crawl/crawls/crawl_commons/repository/filedownload.py

## 抓取结果保存到MongoDB
代码：gemantic_crawl/crawls/crawl_commons/repository/crawl.py

字段：gemantic_crawl/crawls/crawl_commons/items.py


# 环境配置
安装anacoda3，并配置python环境变量指向anacoda3

pip install scrapy

pip install selenium

pip install pymongo

pip install scrapy-redis

pip install simhash

pip install scrapyd

pip install scrapyd-client

pip install schedule

pip install readability-lxml

pip install jieba

pip install newspaper3k

pip install gerapy

pip install html-similarity


安装fireforx

sudo apt install firefox

https://github.com/mozilla/geckodriver/releases

下载对应操作系统的版本

解压后放到anaconda3/bin目录下

# 安装及启动
## scrapyd爬虫任务调度
正式爬虫： gemantic_crawl/crawls

测试爬虫： gemantic_crawl/crawls_test

### 配置
scrapyd.conf

### 启动/停止
启动：start_scrapyd.sh

停止：stop_scrapyd.sh

访问(正式)：http://localhost:6800

访问(测试)：http://localhost:6801

## 爬虫发布
正式爬虫：start.sh （含定时调度程序启动）

停止正式爬虫定时调度：stop.sh

测试爬虫：deploy.sh (只发布爬虫程序)


## 爬虫任务监控及执行程序
说明：一款通过界面调度scrapyd的程序

### 安装
cd gemantic_crawl

sh init_gerapy.sh

### 启动/停止
cd gemantic_crawl/gerapy

启动：sh start_gerapy.sh

停止：sh stop_gerapy.sh

访问：http://localhost:8000

使用：进入clients菜单，添加对应的scrapyd地址即可操作
