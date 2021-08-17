# Docker
## あるコンテナのashに入りたいとき
```
docker exec -it (container_name or container_id) (bash or ash)
```

### cf)  
- django, frontend = bash  
- postgres, nginx = ash  

### ユーザーを指定して入る
コンテナ内で作成したファイル・フォルダに対してpermission deninedが出るのを防ぐため。
```
docker exec -it --user $(id -u $USER) (container_name or container_id) (bash or ash)
```

## postgres接続
```
psql -d sekigaeservice -U django
```
そのほかのコマンドは以下を参照  
https://qiita.com/Shitimi_613/items/bcd6a7f4134e6a8f0621

# docker-compose
コマンドまとめ http://www.code-magagine.com/?p=8506  