Data/Model/TurretEnemy - 2面「雨の夜の荒廃したビル街」の固定砲台の敵モデル

■ ファイル
- TurretEnemy.x            DirectX .x(テキスト)。フレーム Base → Turret → Barrel(親子)。三角形 2,432
- TurretEnemy_Albedo.png   色(1024x1024, RGB)
- TurretEnemy_Normal.png   法線(1024x1024, RGB, DirectX形式 = 緑が下向き。RushEnemy と同じ向き)
- TurretEnemy_Metallic.png 金属度(1024x1024, RGBA。RGB=金属度, A=滑らかさ)
- TurretEnemy_Emission.png 自発光(1024x1024, RGB。光る色は RGB 255,40,150)

■ 形と向き
- Y-up、正面(砲口)は -Z。単位はゲームの単位。
- 各フレームの原点: Base = 底面の中心 (0,0,0) / Turret = 旋回軸の上、土台との接続面 (0,115,0)
  / Barrel = 砲身の上下の軸の中心 (Turret から見て 0,64,-78)。
- Turret は Y軸まわり、Barrel は X軸まわりに回す想定。旋回 360°・砲身 ±50° でめり込みなし(確認済み)。

■ 素材・ライセンス
形状はすべてこのプロジェクト用にスクリプト(Blender 5.2 / bpy)で生成。
テクスチャ4枚もすべてスクリプトで自作(手続き的なノイズ・ボルト・継ぎ目・錆・雨だれ・文字)。
外部のモデル素材・テクスチャ素材・写真は使っていない。文字のフォントは DejaVu Sans
(画像として焼き込み、フォントファイルは同梱しない。DejaVu フォントのライセンスは焼き込み画像の利用を制限しない)。
作成日: 2026-10-31
