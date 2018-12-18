* elk-docker文档 https://elk-docker.readthedocs.io/
* docker pull sebp/elk (elk的集成的镜像)
* 启动 docker run -p 5601:5601 -p 9200:9200 -p 5044:5044 -e ES_MIN_MEM=128m  -e ES_MAX_MEM=1024m -it --name elk sebp/elk
* -e ES_MIN_MEM 是环境 后面要带单位 可以加双引号 ex: ES_MIN_MEM="128m"
* docker-composer启动
* 在目录创建docker-composer，在里面创建 docker-composer.yml 文件
```elk:
  image: sebp/elk
  ports:
    - "5601:5601"
    - "9200:9200"
    - "5044:5044" 
```


