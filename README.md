# スマホアプリバックエンドかつGo練習

## 11/10
### 参考サイト
https://build.yoku.co.jp/articles/8y06pehjpy#section_1_subsection_1
### docker initでファイル自動生成

作成したディレクトリ上でコマンドプロンプト
~~~
docker init
~~~

設定箇所
- 言語　Go
- バージョン　1.24.1?
- port番号　8080

### ローカルにGoをダウンロードした後，Goモジュールの初期化
~~~
$ go mod init プロジェクト名
~~~
実行すると，go.modが生成．次に

### go getでGinをインストール
~~~
$ go get -u github.com/gin-gonic/gin
~~~
実行すると，go.sumが生成．

### main.goを作成

~~~
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()
	r.GET("/helloworld", func(ctx *gin.Context) {
		ctx.JSON(http.StatusOK, gin.H{
			"message": "Hello World!",
		})
	})
	r.Run()
}
~~~


## コンテナの実行
~~~
docker compose up --build
~~~

簡単な確認
$ curl http://localhost:8080/helloworld

