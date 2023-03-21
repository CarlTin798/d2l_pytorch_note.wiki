Python 3.8.16 (default, Jan 17 2023, 22:25:28) [MSC v.1916 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
>>> import torch
>>> x = torch.arange(12)
>>> x
tensor([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

>>> x.shape
torch.Size([12])

>>> X = x.reshape(3,4)
>>> X
tensor([[ 0,  1,  2,  3],
        [ 4,  5,  6,  7],
        [ 8,  9, 10, 11]])

>>> torch.zeros((2,3,4))
tensor([[[0., 0., 0., 0.],
         [0., 0., 0., 0.],
         [0., 0., 0., 0.]],

        [[0., 0., 0., 0.],
         [0., 0., 0., 0.],
         [0., 0., 0., 0.]]])
>>> torch.ones((2,3,4))
tensor([[[1., 1., 1., 1.],
         [1., 1., 1., 1.],
         [1., 1., 1., 1.]],

        [[1., 1., 1., 1.],
         [1., 1., 1., 1.],
         [1., 1., 1., 1.]]])

>>> torch.randn(3,4)
tensor([[-1.0201,  1.2179,  0.6277,  0.5401],
        [ 0.3261, -0.8670,  0.2891,  0.9280],
        [-0.2454,  0.1876,  0.0235, -0.8601]])

>>> torch.tensor([[2,1,4,3],[1,2,3,4],[4,3,2,1]])
tensor([[2, 1, 4, 3],
        [1, 2, 3, 4],
        [4, 3, 2, 1]])

>>> x = torch.tensor([1.0,2,4,8])
>>> y = torch.tensor([2,2,2,2])
>>> x + y, x - y, x * y, x / y, x ** y
(tensor([ 3.,  4.,  6., 10.]), tensor([-1.,  0.,  2.,  6.]), tensor([ 2.,  4.,  8., 16.]), tensor([0.5000, 1.0000, 2.0000, 4.0000]), tensor([ 1.,  4., 16., 64.]))

>>> torch.exp(x)
tensor([2.7183e+00, 7.3891e+00, 5.4598e+01, 2.9810e+03])

>>> X =  torch.arange(12, dtype = torch.float32).reshape((3,4))
>>> Y =  torch.tensor([[2.0,1,4,3],[1,2,3,4],[4,3,2,1]])
>>> torch.cat((X, Y), dim=0), torch.cat((X, Y), dim=1)
(tensor([[ 0.,  1.,  2.,  3.],
        [ 4.,  5.,  6.,  7.],
        [ 8.,  9., 10., 11.],
        [ 2.,  1.,  4.,  3.],
        [ 1.,  2.,  3.,  4.],
        [ 4.,  3.,  2.,  1.]]), tensor([[ 0.,  1.,  2.,  3.,  2.,  1.,  4.,  3.],
        [ 4.,  5.,  6.,  7.,  1.,  2.,  3.,  4.],
        [ 8.,  9., 10., 11.,  4.,  3.,  2.,  1.]]))

>>> X == Y
tensor([[False,  True, False,  True],
        [False, False, False, False],
        [False, False, False, False]])

>>> X.sum()
tensor(66.)

>>> a = torch.arange(3).reshape((3,1))
>>> b = torch.arange(2).reshape((1,2))
>>> a, b
(tensor([[0],
        [1],
        [2]]), tensor([[0, 1]]))

>>> a + b
tensor([[0, 1],
        [1, 2],
        [2, 3]])

>>> X[-1], X[1:3]
(tensor([ 8.,  9., 10., 11.]), tensor([[ 4.,  5.,  6.,  7.],
        [ 8.,  9., 10., 11.]]))

>>> X[1,2] = 9
>>> X
tensor([[ 0.,  1.,  2.,  3.],
        [ 4.,  5.,  9.,  7.],
        [ 8.,  9., 10., 11.]])

>>> X[0:2, :] = 12
>>> X
tensor([[12., 12., 12., 12.],
        [12., 12., 12., 12.],
        [ 8.,  9., 10., 11.]])

>>> before = id(Y)
>>> Y = Y + X
>>> id(Y) == before
False

>>> Z = torch.zeros_like(Y)
>>> print('id(Z):', id(Z))
id(Z): 2061314646400

>>> Z[:] = X + Y
>>> print('id(Z)', id(Z))
id(Z) 2061314646400

>>> before = id(X)
>>> X += Y
>>> id(X) == before
True

>>> A = X.numpy()
>>> B = torch.tensor(A)
>>> type(A), type(B)
(<class 'numpy.ndarray'>, <class 'torch.Tensor'>)

>>> a = torch.tensor([3.5])
>>> a, a.item(), float(a), int(a)
(tensor([3.5000]), 3.5, 3.5, 3)
>>> 