# Usage
`_Matrix`是一个模板类，在`zmatrix.h`文件中，针对不同的数据类型重命名：
```
typedef _Matrix<double>             Matrix;
typedef _Matrix<double>             Matrix64f;
typedef _Matrix<float>              Matrix32f;
typedef _Matrix<signed int>         Matrix32s;
typedef _Matrix<unsigned int>       Matrix32u;
typedef _Matrix<signed short>       Matrix16s;
typedef _Matrix<unsigned short>     Matrix16u;
typedef _Matrix<signed char>        Matrix8s;
typedef _Matrix<unsigned char>      Matrix8u;
```

从上面可以看出`Matrix`是`double`类型的矩阵。

## 定义一个矩阵
```
// 定义一个2x2的矩阵，并赋值
Matrix m1(2, 2);
m1 = {2, 3,
     3, 6};

// 这只是对m1的浅复制
Matrix m2(m1);

// 定义1xn的矩阵
Matrix m3;
m3 = {4, 6, 6};
```

<br><br>
