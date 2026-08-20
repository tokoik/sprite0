# sprite0 - 点によるパーティクル描画サンプルプログラム

## 1. 概要

このプログラムは、OpenGL におけるパーティクル描画および「Point Sprite」の基礎を学ぶための、学生向けのサンプルプログラムです。本プログラムは、以下のブログ記事の解説に沿って学習を進めるための雛形として提供されています。

- [Point Sprite を使ってみる](https://tokoik.github.io/blog/%E8%B3%87%E6%96%99/2006/02/27/texture.html)

このプログラムでは、`GL_POINTS` を用いて多数の点（パーティクル）を噴水のように連続して吹き上げるアニメーションを行います。マウスによる視点移動（トラックボール）に対応しています。

## 2. ビルド方法

このプログラムは [CMake](https://cmake.org/) を用いてビルド環境を整備します。各OSとも、ソースコードが置かれているディレクトリにターミナル（またはコマンドプロンプト）で移動してから、以下の手順を実行してください。なお、プログラムをビルドするためのバイナリディレクトリは、バージョン管理ファイル（.gitignore）の設定に合わせて **build** という名前にします。

### 2.1 Windows (Visual Studio 2022 の場合)

1. コマンドプロンプトまたは PowerShell を開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、CMake で構成を行います。

   ```bat
   mkdir build
   cd build
   cmake .. -G "Visual Studio 17 2022"
   ```

3. 生成された build フォルダ内の sprite0.sln を Visual Studio で開きます。
4. ソリューションエクスプローラーで **sprite0** プロジェクトを右クリックし、「スタートアップ プロジェクトに設定」を選択します。
5. 「ローカル Windows デバッガー」をクリックするか、F5 キーを押してビルドおよび実行します。

### 2.2 macOS (Xcode の場合)

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、Xcode 用のプロジェクトを生成します。

   ```sh
   mkdir build
   cd build
   cmake .. -G Xcode
   ```

3. 生成された build/sprite0.xcodeproj を Xcode で開きます。
4. 左上のスキーム選択（再生ボタンの横）が **sprite0** になっていることを確認します。
5. 「Run」ボタン（再生ボタン）をクリックするか、Command + R を押してビルドおよび実行します。

### 2.3 Ubuntu Linux

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 必要なパッケージ（freeglut3-dev など）がインストールされていることを確認し、以下のコマンドでビルドします。

   ```sh
   mkdir build
   cd build
   cmake ..
   make
   ```

## 3. 使い方

### 3.1 プログラムの起動方法

- **Windows**: `build\Debug\sprite0.exe`
- **macOS**: `open build/Debug/sprite0.app` または Xcode 上で Run
- **Ubuntu Linux**: `cd build && ./sprite0`

### 3.2 操作方法

- **マウスの左ボタンでドラッグ**: 視点を 3 次元的に回転
- **キーボードの q, Q または ESC キー**: プログラムを終了

## 4. 解説

このプログラムは、[Point Sprite を使ってみる](https://tokoik.github.io/blog/%E8%B3%87%E6%96%99/2006/02/27/texture.html) の雛形として用意したものです。まだテクスチャマッピングも Point Sprite も使っておらず、`GL_POINTS` で点を描いているだけなので、点は１画素の大きさで描かれます。

### 4.1 パーティクル (particle.h, particle.cpp)

クラス `particle` は、重力の影響を受けて放物運動をする１個の粒子を表します。

- コンストラクタは、粒子の初期位置を $(0, 1, 0)$ に置き、速度 `v` に乱数で少しばらつきを与えます。
- `update()` は、速度に重力加速度 `g` を加えてから位置を更新します。位置が落下面の高さ `h` を下回ったら、速度の符号を反転して減衰率 `a` を掛け、跳ね返らせます。
- `gravity()`, `height()`, `attenuation()` は、それぞれ重力加速度・落下面の高さ・跳ね返りの減衰率を設定する静的メンバ関数です。
- `getPosition()` は、粒子の現在位置を格納した配列の先頭のポインタを返します。

### 4.2 パーティクルの管理と描画 (main.cpp)

- パーティクルは `std::deque<particle>` に保持します。`scene()` が呼ばれるたびに、先頭に新しいパーティクルを一つ追加し、`MAX_PARTICLES` (800) を超えたら末尾の一つを取り除きます。
- 追加したパーティクルは `glBegin(GL_POINTS)` 〜 `glEnd()` の間で `glVertex3dv()` により描画し、同時に `update()` で位置を更新します。

  ```cpp
  /* パーティクルを描く */
  glColor3d(1.0, 1.0, 1.0);
  glBegin(GL_POINTS);
  for (std::deque<particle>::iterator ip = particles.begin();
       ip != particles.end(); ++ip) {
    glVertex3dv(ip->getPosition());
    ip->update();
  }
  glEnd();
  ```

- 陰影付けは行わないので、`init()` で `glDisable(GL_LIGHTING)` としています。また、落下面の高さは `particle::height(HEIGHT)` により `-1.0` に設定しています。
- `idle()` で常に再描画を要求しているため、アニメーションが継続します。マウスのドラッグによる視点の回転は trackball.cpp が処理します。

ブログ記事では、このプログラムに `glPointSize()` による点の大きさの指定、テクスチャマッピング、Point Sprite、アルファテスト、および距離に応じた点の大きさの制御を順に追加していきます。その結果が [sprite1](https://github.com/tokoik/sprite1) です。
