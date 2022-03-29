<img width="709" alt="Screen Shot 2022-03-29 at 4 38 08 PM" src="https://user-images.githubusercontent.com/76509884/160558964-1ff98648-539e-4a9c-b70e-3eecc23bc15f.png">

<br><br>
원기둥과 광선의 교점을 아래와 같은 식으로 표현할 수 있다.

<img width="709" alt="Screen Shot 2022-03-29 at 4 31 03 PM" src="https://user-images.githubusercontent.com/76509884/160558465-9d830c60-350f-4585-934e-23c0fd08237f.png">

<br><br>
여기서 상수 ⍺를 구하기 위해 전부 우변으로 옮겨주자.

<img width="709" alt="Screen Shot 2022-03-29 at 4 31 15 PM" src="https://user-images.githubusercontent.com/76509884/160558481-52c54114-738e-42f2-915e-b34a1125f99f.png">

<br><br>
**n**은 단위벡터이므로 길이가 1인 점을 이용해 양변에 **n**를 내적해준다.

여기서 **q**와 **n**은 항상 90°이기에 이 둘의 내적은 0이 된다는 것을 잊지말자.

<img width="709" alt="Screen Shot 2022-03-29 at 4 31 26 PM" src="https://user-images.githubusercontent.com/76509884/160558485-ef24cb3e-8440-4488-b665-58cc66b6cc50.png">

<br><br>
식 (1)에 ⍺를 대입하고 **q**를 구해보자.

<img width="709" alt="Screen Shot 2022-03-29 at 4 31 55 PM" src="https://user-images.githubusercontent.com/76509884/160558488-94893ee0-8f2e-43f4-a200-f2d74063db55.png">

<br><br>
⍺가 0부터 지정된 높이 h까지의 범위를 갖는 동안, 원기둥의 방정식은 곧 원의 방정식과 동일하다.

식 (6)을 **q**·**q** - r^2 = 0에 대입해서 짝수공식에 필요한 a, b', c를 구해보자.

<img width="709" alt="Screen Shot 2022-03-29 at 4 32 03 PM" src="https://user-images.githubusercontent.com/76509884/160558491-f3414ed3-d9aa-4120-a4b6-482ee4f5c1e0.png">

<br><br>
이 이차방정식의 해를 구하는 것을 코드로 구현하고,

교점에서의 normal vector인 **q**를 식 (4)를 통해 계산해주면 원기둥 그리기 완료!