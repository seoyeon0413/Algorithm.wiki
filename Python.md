### Get Input
ex.
~~~python
# N, M, K를 공백으로 구분하여 입력받기
n, m, k = map(int, input().split())
# N개의 수를 공백으로 구분하여 입력받기
data = list(map(int, input().split()))
~~~

### ord
: ASCII 코드 리턴
ex.
~~~python
column = int(ord(input_data[0])) - int(ord('a')) + 1
~~~

### row, column 이동
~~~python
dx = [0,0,-1,1]
dy = [-1,1,0,0]

for plan in plans:
  for i in range(len(move_types)):
    if plan == move_types[i]:
      nx = x + dx[i]
      ny = y + dy[i]
~~~
~~~python
steps = [(-2, -1), (-1, -2), (1, -2), (2, -1), (2, 1), (1, 2), (-1, 2), (-2, 1)]

for step in steps:
  next_row = row + step[0]
  next_col = column + step[1]
~~~