# Googleマップと位置情報
* このサンプルコードでは、アプリ内でGoogleマップを扱う方法を紹介する
* 最新のAPIを利用すると、大まかな位置情報を即座に取得できる

#### 確認すべきファイル
* manifests/AndroidManifest.xml
 * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_googlemaps/MainActivity.java
 * ロジック
* res/layout/activity_main.xml
 * 画面レイアウト
* res/values/google_maps_api.xml
 * Google Maps APIの属性情報


## Google Maps API
#### 事前準備

#### 実装


## 位置情報の取得
* FusedLocationProvider APIを使うと、GPSとネットワーク情報を適切に組み合わせて位置測位をしてくれる
* 位置情報のキャッシュ機能があるため、大まかな現在地を瞬時に取得できる
* ただし「Google Play開発者サービス」が必要なので、インストールされていない場合はGoogle PLAYに誘導する


## Geocoder API
* 位置座標から住所・郵便番号を割り出したり、住所・郵便番号から位置座標を割り出したりできるAPI
* 海外のデータがヒットする場合もあるので注意する
```
    Geocoder geocoder = new Geocoder(this, Locale.JAPAN);
    List<Address> list_address = geocoder.getFromLocation(location.getLatitude(), location.getLongitude(), 1);
    if(!list_address.isEmpty()) {
        Toast.makeText(this, list_address.get(0).getAddressLine(1), Toast.LENGTH_SHORT).show();
    }
```