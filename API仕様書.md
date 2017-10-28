優先度が高いものから順に書いていきます。

まず，APIとのデータのやり取りはすべてJSON形式で行われます。
また，以下にファイルの型をfileとメタっぽく書きましたが，具体的な形はうまく考えて下さい・・・
`更新日時`，`拡張子`，`ファイルサイズ`，`タグ`などを含むといいんじゃないかなと思います

## Upload
#### route
POST `/api/upload`
#### params
```
{uid: string, file: file}
```
#### response
200
```
{}
```
500
```
{}
```

## Search
#### route
POST `/api/search`
#### params
```
{uid: string, keywords: string[]}
```
#### response
```
{files: file[]}
```

## Login
#### route
POST `/api/login`
#### params
```
{email: string, password: string}
```
#### response
200
```
{uid: string}
```,
404 // 失敗した場合
```
{}
```

## Register
#### route
POST `/api/register`
#### params
```
{email: string, password: string}
```
#### response
200
```
{uid: string}
```,
409 // すでにメールアドレスが存在する場合
```
{}
```