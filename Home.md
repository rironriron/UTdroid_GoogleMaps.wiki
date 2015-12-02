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
#### 事前準備（API Keyの取得）

#### 実装（レイアウト）
* 配置に特段の制約はないが、ScrollViewに入れるとスワイプ操作が干渉するので注意。
```
    <!-- GoogleMapsが表示されるView -->
    <fragment
        android:id="@+id/map"
        android:name="com.google.android.gms.maps.SupportMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```
#### 実装（ロジック）
```
    /* Google Mapsの初期化 */
    GoogleMap mapView = ((SupportMapFragment) getSupportFragmentManager().findFragmentById(R.id.map)).getMap();

    /* 各種UIの設定（全てを指定する必要はない）
    MapsInitializer.initialize(this);
    mapView.setMyLocationEnabled(true);
    mapView.getUiSettings().setCompassEnabled(true);
    mapView.getUiSettings().setIndoorLevelPickerEnabled(false);
    mapView.getUiSettings().setMapToolbarEnabled(false);
    mapView.getUiSettings().setMyLocationButtonEnabled(false);
    mapView.getUiSettings().setRotateGesturesEnabled(true);
    mapView.getUiSettings().setScrollGesturesEnabled(true);
    mapView.getUiSettings().setTiltGesturesEnabled(false);
    mapView.getUiSettings().setZoomGesturesEnabled(true);
    mapView.getUiSettings().setZoomControlsEnabled(false);

    /* デフォルトの位置を東京駅に設定 */
    CameraUpdate cameraUpdate = CameraUpdateFactory.newLatLngZoom(new LatLng(35.681382, 139.766084), 14);
    mapView.moveCamera(cameraUpdate);
```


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