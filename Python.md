### Get Input
~~~python
# N, M, K를 공백으로 구분하여 입력받기
n, m, k = map(int, input().split())
# N개의 수를 공백으로 구분하여 입력받기
data = list(map(int, input().split()))
~~~

### ord
: ASCII 코드 리턴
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

## 자료구조
### 스택(Stack)
~~~python
stack = []
stack.append(5)
stack.append(2)
stack.append(3)
stack.append(7)
stack.pop()
stack.append(1)
stack.append(4)
stack.pop()

print(stack) # 최하단 원소부터 출력
print(stack[::-1]) # 최상단 원소부터 출력
~~~
- 결과
[5,2,3,1]
[1,3,2,5]

### 큐(Queue)
~~~python
from collections import duque

# Queue 구현을 위해 deque 라이브러리 사용
queue = deque()

queue.append(5)
queue.append(2)
queue.append(3)
queue.append(7)
queue.popleft()
queue.append(1)
queue.append(4)
queue.popleft()

print(queue) # 먼저 들어온 순서부터 출력
queue.reverse() # 다음 출력을 위해 역순으로 바꾸기
print(queue) # 나중에 들어온 원소부터 출력
~~~
- 결과
deque([3,7,1,4])  
deque([4,1,7,3])

### 람다(lambda)
lambda 인자 : 표현식, 원소

### sorted()
sorted(arr, key=lambda x:x[1]) -> 뒤에 기준이 되는 key값을 lambda를 사용해서 적어주기

### 빠르게 입력받기
~~~python
import sys
# 하나의 문자열 데이터 입력받기
input_data = sys.stdin.readline().rstrip()

# 입력받은 문자열 그대로 출력
print(input_ata)
~~~
- rstrip(): readline()으로 입력하면 입력 후 엔터가 줄 바꿈 기호로 입력되는데, 이 공백 문자를 제거하기 위해 사용