

1) git status
2) git add файл (можно через IDEA, если файлов много)
3) git status (убедиться что файлы добавлены)
4) git commit -m '[IT-XXXX] Title task'
5) git log (убедиться что есть Change-Id)
6) git push origin development( название ветки)

Срезать ветку
git checkout development (Если мы не на development)
git pull
git checkout -b имя_ветки
git push -u origin имя_ветки