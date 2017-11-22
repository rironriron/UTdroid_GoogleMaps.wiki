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
詳細は[Google Developers](https://developers.google.com/maps/documentation/android-api/start#the_google_maps_api_key)を参照のこと
###### Google Play servicesのインストール
* Android SDK Managerを開く
    * 上部メニュー →「Tools」→「Android」→「SDK Manager」
* Google Play servicesをインストール
    * SDK Toolsタブの中から「Google Play services」にチェックを入れて「Apply」

###### APIキーの取得
* APIキーはコンパイル時の署名キーに依存するため、デバッグ用と本番用で差し替えが必要であることに注意
* [Google Developers Console](https://console.developers.google.com/)を開く

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole1.png" width="588px">

* プロジェクトを新規作成する
    * 各Google API用のKeyはプロジェクトに紐付ける形で登録する

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole2.png" width="588px">

* 適当なプロジェクト名を入力する

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole3.png" width="588px">

* プロジェクトの一覧から、先ほど作成したプロジェクトを選択して開く

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole5.png" width="588px">

* 左上のメニューを開き、「APIとサービス」→「ライブラリ」を選択

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole6.png" width="588px">

* 利用したいAPIを選ぶ
    * ここでは「Google Maps Android API」をクリック

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole7.png" width="588px">

* 「有効にする」をクリック

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole8.png" width="588px">

* 左のメニューから「認証情報」をクリック

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole9.png" width="588px">

* 「認証情報を作成」をクリック

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole10.png" width="588px">

* 「APIキー」をクリック

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole11.png" width="588px">

* 表示されたAPIキーを res/values/google_maps_api.xml の所定の位置に（YOUR_KEY_HEREを置き換える形で）書き込む

```
<resources>
    <!-- Google Developers Consoleで取得したAPI Keyを記入する。そのまま使わないこと！ -->
    <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">
        AIzaSyAwQal4jK6TqIEkDAnrF3gznniEkW8Bln0
    </string>
</resources>
```

<img src="https://raw.github.com/wiki/rironriron/UTdroid_GoogleMaps/DevelopersConsole12.png" width="588px">

* APIキーの不正利用を防止するため、アプリのパッケージ名と署名キーを登録することも可能
    * 名前欄にアプリ名を入力する
    * アプリのパッケージ名と署名キーのフィンガープリントを入力

```
  フィンガープリントの調べ方
    【Windows/Mac/Linux】
    上部メニュー →「File」→「New」→「Google」→「Google Maps Activity」
    生成された res/values/google_maps_api.xml の中にフィンガープリントが記載されている
    （既に google_maps_api.xml が存在する場合は、再生成されないので注意）

    【Mac/Linux】
    ターミナルで以下のコマンドを実行（keystoreの位置は適宜指定。デバッグ用keystoreの場合はパスワード入力不要）
    $ keytool -v -list -keystore ~/.android/debug.keystore
```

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
* Android 6.0以降では、Dangerous Permissionsに指定されているため、アプリ実行時にユーザに許可を取る必要がある
```
    /* Android 6.0以上かどうかで条件分岐 */
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
        /* Permissionを取得済みかどうか確認 */
        String[] dangerousPermissions = new String[]{Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION};
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED
                || ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            /* 未取得ならPermissionを要求 */
            requestPermissions(dangerousPermissions, LOCATION_REQUEST_CODE);
        }else{
            /* 取得済みなら位置情報の取得を開始 */
            connectGoogleApiClient();
        }
    }else{
        /* Android 6.0未満なら位置情報の取得を開始 */
        connectGoogleApiClient();
    }
```
```
    /*
     * Android 6.0以上のDANGEROUS_PERMISSION対策
     */
    @Override
    public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
        if (requestCode == LOCATION_REQUEST_CODE) {
            // Permissionが許可された
            if (grantResults.length == 0) {
                return;
            }else if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                connectGoogleApiClient();
            } else {
                Toast.makeText(this, "現在地の取得を許可して下さい。", Toast.LENGTH_SHORT).show();
            }
        }
    }
```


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

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)