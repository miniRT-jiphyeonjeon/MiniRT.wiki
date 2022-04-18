<img width="709" alt="Screen Shot 2022-04-13 at 5 23 34 PM" src="https://user-images.githubusercontent.com/76509884/163133498-d096387a-21e8-4f2c-b575-e6600f4c6aed.png">

<br><br>
공식을 구하기 위한 시작은 원기둥과 동일하다. 높이에 해당하는 ⍺도 동일하다.

(⍺에 대한 방향을 반대로 적용하면 식이 좀 더 간단해 질 수도 있겠다.)

<img width="709" alt="Screen Shot 2022-04-13 at 5 23 48 PM" src="https://user-images.githubusercontent.com/76509884/163133512-05c8d4cb-047f-413b-b3ed-b0205209d64a.png">

<br><br>
원기둥과 다른 점이 있다면, **q**·**q** - r^2 = 0에 해당하는 r값이 ⍺에 따라 달라진다는 것이다.

⍺가 0일 때, 즉 전체 높이 h일 때가 반지름 r이라고 한다면, 임의의 ⍺에서 반지름 r’은 비례식을 통해 구할 수 있다.

<img width="709" alt="Screen Shot 2022-04-13 at 5 24 08 PM" src="https://user-images.githubusercontent.com/76509884/163133514-99181b63-7743-4f15-ae98-67c9110d2b10.png">

<br><br>
이 r을 공식에 다시 집어넣고 짝수공식에 필요한 a, b’, c를 구하면......

그 과정이 번거롭긴 하지만 원기둥에서 계산된 a, b’, c에 상수가 추가된 형태로 나오게 된다.

<img width="709" alt="Screen Shot 2022-04-13 at 5 24 29 PM" src="https://user-images.githubusercontent.com/76509884/163133516-84717239-b7ff-4272-b4fb-e520925c62e0.png">
<img width="709" alt="Screen Shot 2022-04-13 at 5 24 47 PM" src="https://user-images.githubusercontent.com/76509884/163133519-7e5f44c0-e77b-47f6-9bf2-c149e972f362.png">
<img width="709" alt="Screen Shot 2022-04-13 at 5 24 52 PM" src="https://user-images.githubusercontent.com/76509884/163133524-05e2eb5f-774f-420b-b9d7-9acbd821d81b.png">

<br><br>
원기둥의 normal vector는 **q**를 그대로 사용할 수 있었지만, 원뿔에서는 추가적인 계산이 필요하다.

<img width="709" alt="Screen Shot 2022-04-18 at 11 04 40 AM" src="https://user-images.githubusercontent.com/76509884/163743187-b5978d97-4bf4-4544-a2e8-306131b6ddce.png">

<br><br>
수직인 두 vector로 만들 수 있는 삼각형이 있을 때 대각선에서의 접선 vector를 구하는 방법은

왼쪽 그림과 같이 vector들을 90도 회전시켜 계산하는 것이다.

이 그림을 오른쪽 원뿔에 적용시켜보면, a에 해당하는 것은 h - ⍺일 것이고, b에 해당하는 것은 해당 위치에서의 반지름인 r’이 된다.

따라서 구하고자 하는 vector t는 아래 식으로 구할 수 있다. (마지막에 unit vector로 만들어주는 것을 잊지 말자.)

<img width="709" alt="Screen Shot 2022-04-18 at 11 06 42 AM" src="https://user-images.githubusercontent.com/76509884/163743334-f6cfcfbf-3c88-4047-8661-daacfd0a4722.png">

