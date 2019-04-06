# Herokuリポジトリにプッシュ
## herokuのリポジトリ
```https://git.heroku.com/apex-legends-report-jp.git```

## githubのリポジトリ
```https://github.com/yamaguchi-milkcocholate/ApexLegendsReportJP.git```

## コマンド
```console
git remote -v
# origin https://github.com/yamaguchi-milkcocholate/ApexLegendsReportJP.git

git remote add heroku-deploy https://git.heroku.com/apex-legends-report-jp.git
git push heroku-deploy master
```

# Herokuをデプロイ
## ソースに$DATABASE_URLがあることを確認
```config/database.php```

## herokuからPostgresqlを作成
```
heroku addons:create heroku-postgresql:hobby-dev
```

## herokuに入って
```
heroku run bash -a apex-legends-report-jp

# マイグレーション
php artisan migrate

# javaのパスを通す
export JAVA_HOME=/app/jdk1.8.0_201/bin
export PATH="$PATH:$JAVA_HOME"

# ポートを確認
ss -antu
```


