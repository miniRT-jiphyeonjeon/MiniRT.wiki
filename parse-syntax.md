**rt파일에 대한 파싱 순서 수정.**

**Mandatory** 기준 파싱
```
[x,y,z point] [braghness ratio] [normalized vector] [diameter] [height] [FOV] [RGB]

A	[bright ratio]	[RGB]
C	[x,y,z point]	[normalized vector]	[FOV]
L	[x,y,z point]	[braghness ratio]	[RGB]
sp	[x,y,z point]	[diameter]		[RGB]
pl	[x,y,z point]	[normalized vector]	[RGB]
cy	[x,y,z point]	[normalized vector]	[diameter]	[height]	[RGB]
co	[x,y,z point]	[normalized vector]	[diameter]	[height]	[RGB]
```

**Bonus** 기준 파싱
```
[x,y,z point] [braghness ratio] [normalized vector] [diameter] [height] [FOV] [texture info] [object spec]

A	[bright ratio]	[RGB]
C	[x,y,z point]	[normalized vector]	[FOV]
L	[x,y,z point]	[braghness ratio]	[RGB]
sp	[x,y,z point]	[diameter]		[texture info]	[object spec]
pl	[x,y,z point]	[normalized vector]	[texture info]	[object spec]
cy	[x,y,z point]	[normalized vector]	[diameter]	[height]	[texture info]	[object spec]
co	[x,y,z point]	[normalized vector]	[diameter]	[height]	[texture info]	[object spec]
```

추가된 부분의 문법
```
[texture info]
rgb [color1]
ck [color1] [color2] [width] [height]
bm [texture file] [bumpmap file]

[object spec]
[kd] [ks] [ksn]
```

이전 Bonus_object parse
```
sp	... [RGB]	[object spec]	[texture info]
pl	... [RGB]	[object spec]	[texture info]
cy	... [RGB] 	[object spec]	[texture info]
co	... [RGB] 	[object spec]	[texture info]
```