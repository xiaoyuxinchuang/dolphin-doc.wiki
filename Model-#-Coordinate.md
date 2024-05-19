# 坐标对象

根据定位类型的不同(室内、室外)以及坐标计算标准的不同, 会存在不同格式的坐标数据, 系统把不同的坐标类型做了抽象统一, 以便于传输和解析

## 坐标对象接口定义

```java
public interface Coordinate {
    /**
     * 坐标类型
     */
    CoordinateType getType();

    /**
     * 以字符串方式表示的坐标, 不同类型的坐标格式不同
     */
    String getCoordinate();
}
```

## 室外定位

### 大地坐标

所有类型的大地坐标都包含3个坐标字段, 用实数`L`, `B`, `H`分别表示经度, 纬度和高度(海拔)
* `L`东经为正, 取值范围`[-180, 180]`, 其中`-180`和`180`指同一条经线;
* `B`北纬为正, 取值范围`[-90, 90]`, 赤道为`0`, 北极为`90`, 南极为`-90`

```java
public interface GeoCoordinate extends Coordinate {
    /**
     * longitude
     */
    BigDecimal getL();

    /**
     * latitude
     */
    BigDecimal getB();

    /**
     * height
     */
    BigDecimal getH();
}
```

大地坐标的字符串表达格式: ```L,B,H```, 当不需要表达高度时, 格式为```L,B```, 例如```123.56,-45.43```表示: 东经123.56度, 南纬45.43度

```java
public String getCoordinate() {
        return l.toString() + ',' + b.toString() + (h == null ? "" : ',' + h.toString());
    }
```

系统支持的大地坐标系类型:

* WGS84
* GCJ02 (默认类型)
* BD09

## 室内定位
