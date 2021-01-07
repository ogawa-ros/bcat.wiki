bcat では、データの格納に、dataclasses module を使います。
dataclasses では、型制約を行うことがデフォルトになっています。python としては独特な記法ですが、機会があれば調べてみるといいでしょう。
以下では、各データフォーマットの定義と使い方をまとめます。

以下のフォーマット達はそのうちサブモジュールにして呼び出せるようにします。

# 共通のデータ構造
## 周波数ヘッダー
### これは何か
- 周波数情報を保存する dataclass です
- cdelt, crval, crpix を指定します (FITS ヘッダと同じ)
  - index は 0 からスタートするので注意してください (FITS の場合 1 からスタートする)
  - cdelt, crval は単位 (astropy.units) 付きで指定します


### 定義
```
import dataclasses
import numpy
import astropy.units

@dataclasses.dataclass
class freq_axis:
    cdelt: astropy.units.Unit = 0 * astropy.units.Hz
    crval: astropy.units.Unit = 0 * astropy.units.Hz
    crpix: int = 0
    
    def __post_init__(self):
        self.cdelt = self.cdelt.to('Hz')
        self.crval = self.crval.to('Hz')
        pass
    
    def get_axis(self, num):
        return ((numpy.arange(num) - self.crpix) * self.cdelt + self.crval).to('GHz')
```

### 使い方
```
f = freq_axis(60*astropy.units.kHz, 229*astropy.units.GHz)
f
# >> freq_axis(cdelt=<Quantity 60000. Hz>, crval=<Quantity 2.29e+11 Hz>, crpix=0)

f.get_axis(10)
# >> [229, 229.00006, 229.00012, 229.00018, 229.00024, 229.0003, 229.00036, 229.00042, 229.00048, 229.00054]GHz
```

# Stage 1 のデータ構造

## これは何か
Stage 1 用の共通データフォーマットです。
Stage 1 では、生データ (チョッパーホイール前) を保持します。

以下のパラメータを持ちます：
- label : 観測データを一意に識別するラベル(文字列)を指定します。他の観測データと一致してはいけません。
- spectrum : スペクトルデータです。axis0 = 観測点数、axis1 = 周波数軸、にしてください。
- obsmode : 観測モードを指定します。'HOT', 'OFF', 'ON' のリストです。
  - リストのサイズは、spectrum の観測点数と同じでないとエラーになります。
- coord : astropy の SkyCoord オブジェクトを指定します。
  - リストのサイズは、spectrum の観測点数と同じでないとエラーになります。
  - SkyCoord オブジェクト生成時に、obstime と location も必ず指定してください(無いとドップラートラッキングができず、imagingでエラーとなります)。
- rf : spectrum の周波数軸の情報です。周波数ヘッダー dataclass (freq_axis) を指定します。

## 定義
```
import dataclasses
import typing
import numpy
import astropy.units

@dataclasses.dataclass
class stage1:
    label: str = ''
    obsmode: typing.List[str] = dataclasses.field(default_factory=list)
    coord: numpy.array = numpy.array([])
    spectrum: numpy.array = numpy.array([])
    rf: freq_axis = freq_axis()
        
    def __post_init__(self):
        if len(self.obsmode) != len(self.coord):
            raise Exception(f'Array length is different between obsmode and coord: ({len(self.obsmode)}, {len(self.coord)})')
            
        if len(self.obsmode) != self.spectrum.shape[0]:
            raise Exception(f'Array length is different between obsmode and spectrum: ({len(self.obsmode)}, {self.spectrum.shape[0]})')
        
        pass
        
    def get_rf_axis(self):
        return self.rf.get_axis(self.spectrum.shape[1])
```

## 使い方
```
label = 'test-obs'

loc1p85 = astropy.coordinates.EarthLocation(
        lon = 138.472153 * astropy.units.deg,
        lat = 35.940874 * astropy.units.deg,
        height = 1386 * astropy.units.m,
)

tobs = astropy.time.Time(
    numpy.linspace(time.time(), time.time()+60, 601),
    format='unix',
)

coord = astropy.coordinates.SkyCoord(
    ra = numpy.linspace(83.809-0.1, 83.809+0.1, 601) * astropy.units.deg,
    dec = numpy.ones(601)* -5.372639 * astropy.units.deg,
    frame = 'icrs',
    obstime = tobs,
    location = loc1p85,
)

sp = numpy.array([numpy.random.randn(32768) for _ in range(601)])

obsmode = ['HOT', 'OFF'] + ['ON' for _ in range(601-2)]

f = freq_axis(60*astropy.units.kHz, 229*astropy.units.GHz)

d = stage1(label=label, obsmode=obsmode, coord=coord, spectrum=sp, rf=f)

d.spectrum
# >> array([[ 1.32233424,  0.98936041, -0.00490883, ..., -0.67274291,
         0.79109609, -0.43223122],
       [ 0.30733928, -0.73353007,  0.8207545 , ...,  0.99725077,
        -0.80161641, -0.12304898],
       [ 0.0148019 , -1.73053002, -0.90921574, ..., -0.93919334,
         0.60204001, -1.00509811],
       ...,
       [ 0.40665753, -0.75764622, -1.52188162, ...,  0.04818281,
        -0.42620247,  0.14689391],
       [-0.65653979, -0.83904088, -1.10441717, ...,  0.5367007 ,
         0.46033359, -0.18843233],
       [ 1.10605206, -0.42183867, -2.03860941, ...,  0.12600075,
        -0.29964143,  0.7440794 ]])

d.coord.obstimea
# >> <Time object: scale='utc' format='unix' value=[1.61000734e+09 1.61000734e+09 ... 1.61000740e+09]>

```