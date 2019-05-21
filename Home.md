# simple_apache

* `cd simple_apache`
* `docker build -t my-apache2 .`
* `docker run -dit --name my-running-app -p 8080:80 my-apache2`

[参考](https://qiita.com/sachiko-kame/items/b91e47f0ad90ddc32498)


# 忘れずに
`docker stop <終わらせたいコンテナid>` 指定したコンテナを終了させる。
