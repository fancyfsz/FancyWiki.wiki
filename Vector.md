## 几何入门

>  几何：数学研究的分支 
>
>  关心的问题：形状，大小，图形的相对位置，空间的属性。 

**点，向量，矩阵，法向量** 

> 这些概率是基础中的基础，它们对于计算机图形学的重要性就像字母表对于文学的重要性一样。 

**线性代数** 

> 只跟向量打交道的数学分支 

## 向量 

> 向量可以表示为一组实数的数组，而且数组的长度可以是任意的，在数学上也被称为元组(tuple) 

> n-tuple即为有n个元素的向量 

#### 表示法 

$$ V = (a,b,c,d,e,f) $$ 

#### 应用

1. 表示空间中的一个点或者方向 

2. 通过线性变换可以方便而强大的修改向量 

#### 点或者方向 

$$ V = (x,y,z) $$ 

**齐次(Homogeneous)坐标** 

> 齐次概念的引入是非常重要的，目的是为了数学上的方便性, 主要用于乘法运算 

$$ P_{H} = (x,y,z,w) $$ 

**用于点的平移运算** 

$$ P -> Translate ->P_{T}$$ 

**用于方向的旋转运算** 

$$ V -> Rotate -> V_{T}$$ 

#### 向量的长度(length or magnitude) 

> 长度是1的话我们称该向量已被规范化，即单位向量 

**向量的规范化过程通常是bug的源头，因此每次在声明一个向量的时候，我们都要考虑这个向量是否需要规范化** 

#### 法向量(Normals) 

> CG或者几何里面描述几何物体的表面的一个点的朝向的术语。法向量在阴影绘制上扮演了重要的角色，通常用于计算物体的明暗度。 

### c++表示示例 

```
template<typename T> 
class Vec3 
{ 
public: 
	Vec3():x(T(0)), y(T(0)), Z(T(0)) {} 
	Vec3(const T &t): x(t.x), y(t.y), z(t.z) {} 
	Vec3(T tx, T ty, T tz): x(tx), y(ty), z(tz) {} 
	T x,y,z;
}; 

typedef Vec3<float> Vec3f; 
typedef Vec3<double> Vec3d; 
```

#### 常用操作 

1. 求向量的长度 

$$ \Vert{V}\Vert = \sqrt{V.x*V.x + V.y*V.y + V.z*V.z}$$ 

2. 规范化向量，即求单位向量（unit_vector） 

$$ N = \frac{V}{\Vert{V}\Vert} $$ 

```c++
template<typename T>
```

3. 求点积 

**返回值是一个数** 

$$ A\cdot{B} = A.x*B.x + A.y*B.y + A.z*B.z $$ 

```c++
//伪码
```

> 几何意义：A和B的点积，即A在B上的Scaler Projection;反之，B和A的点积，即B在A上的Scaler Projection 

> 多用于求夹角，余弦为cos, 反余弦为acos 

$$ \theta = cos^{-1}(\frac{A\cdot{B}}{\Vert{A}\Vert\Vert{B}\Vert})$$ 

4. 求叉积 

**返回值是一个向量** 

**而且结果向量与两个参数向量是正交的（orthogonal）** 

**即A和B共同决定了一个平面，C与平面垂直** 

$$ C = A\times{B} $$ 

$$ C_{X} = A_{Y}*B_{Z} - A_{Z}*B_{Y} $$ 

$$ C_{Y} = A_{Z}*B_{X} - A_{X}*B_{Z} $$ 

$$ C_{Z} = A_{X}*B_{Y} - A_{Y}*B_{X} $$ 

> 应用于建立局部坐标系 

性质：anticommutative（即交换两个参数的位置，得到的结果是上次结果的取反） 

$$ A\times{B} = C $$ 

$$ B\times{A} = -C $$ 

5. 加减乘除法 

这一部分都非常直觉化，代码部分也是进行一些操作符重载即可，略。 

