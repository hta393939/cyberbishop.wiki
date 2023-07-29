以下は VRM 0.0 のもの．VRM 1.0 では変更されている．

|uniform|型|説明|
|-|-|-|
|_Color|(1,1,1,1)|色|
|_MToonVersion|数値||
|_ShadeColor|(0.97, 0.81, 0.86, 1)|影色|
|_MainTex||メインのテクスチャ|
|_MainTex_ST|(0, 0, 1, 1)|始点と比率|
|_ShadeToony|数値|0.0 Lambert - 1.0 Toon|
|_ShadeShift|数値|-1.0 影ほぼない - 0.0 中間ぐらい - 1.0 影ばっかり|
|_DebugMode|数値|0: None, 1: Normal, 2: LitShadeRate, 3: UV|
|_BlendMode|数値|RenderMode ? 0: Opaque, 1: Cutout, 2: Transparent, 3: TransparentWithZWrite|
|_CullMode|数値|0: Off, 1: Front, 2: Back|
|_LightColorAttenuation|0.0||
|_UvAnimMaskTexture|||
|_UvAnimScrollX|0||
|_UvAnimScrollY|0||
|_UvAnimRotation|0||

https://note.com/suzutsuk1/n/n7039f612de19  
げっ、LightColorAttenuation 大事なのか;;

||||
|-|-|-|
|_EmissionColor|(0,0,0,1)|色|
|_EmissionMap|THREE.Texture|発光|
|_OutlineColor|(0,0,0,1)|色|
|_OutlineWidthTexture||モノクロ|
|_OutlineWidth|0.5|0.05 とか|
|_OutlineColorMode||0: FixedColor 1: MixedLighting|
|_OutlineWidthMode||0: None 1: World 2: Coordinate|


