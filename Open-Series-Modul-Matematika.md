## Radian ke derajat

Rumus:
```
derajat = radian * 180 / π
```

Fungsi [sumber kode [disini](https://github.com/bellshade/OpenSeries/blob/11ea1de5b7cbb8fa09b8b8a1097e5913bb2bdd05/OpenSeries/matematika.py#L7C1-L7C71)]
```python
def radian_ke_derajat(radian: Union[float, int]) -> Union[float, str]:
```

Contoh kode
```python
import OpenSeries.matematika as matematika

radian = 1
print(matematika.radian_ke_derajat(radian))
# 57,296
```

***


## Luas Lingkaran

Rumus:
```
L = πr²
```

Fungsi [sumber kode [disini](https://github.com/bellshade/OpenSeries/blob/11ea1de5b7cbb8fa09b8b8a1097e5913bb2bdd05/OpenSeries/matematika.py#L20C1-L20C66)]
```python
def luas_lingkaran(jari: Union[float, int]) -> Union[float, str]:
```

Contoh kode
```python
import OpenSeries.matematika as matematika

jari = 10
print(matematika.luas_lingkaran(jari))
# 314
```

***

## Keliling Lingkaran

Rumus:
```
K = 2πr
```

Fungsi [sumber kode [disini](https://github.com/bellshade/OpenSeries/blob/11ea1de5b7cbb8fa09b8b8a1097e5913bb2bdd05/OpenSeries/matematika.py#L35C1-L35C70)]:
```python
def keliling_lingkaran(jari: Union[float, int]) -> Union[float, str]:
```

Contoh Kode:
```python
import OpenSeries.matematika as matematika

jari = 10
print(matematika.keliling_lingkaran(jari))
# 62,8
```

***

## Diameter Lingkaran

Rumus:
```
d = 2r
```

Fungsi [sumber kode [disini](https://github.com/bellshade/OpenSeries/blob/11ea1de5b7cbb8fa09b8b8a1097e5913bb2bdd05/OpenSeries/matematika.py#L50C1-L50C70)]
```python
def diameter_lingkaran(jari: Union[float, int]) -> Union[float, str]:
```

Contoh Kode
```python
import OpenSeries.matematika as matematika

jari = 10
print(matematika.diameter_lingkaran(jari))
# 20
```

***

## Persamaan Kuadrat

Rumus:
```
ax² + bx + c = 0
```

Fungsi [sumber kode [disini](https://github.com/bellshade/OpenSeries/blob/11ea1de5b7cbb8fa09b8b8a1097e5913bb2bdd05/OpenSeries/matematika.py#L65)]
```python
def persamaan_linear(
    a: Union[int, float], b: Union[int, float], c: Union[int, float]
) -> Union[float, int, str]:
```

Contoh Kode
```python
import OpenSeries.matematika as matematika

print(matematika.persamaan_kuadrat(1, -3, 2))
# 2,0
```