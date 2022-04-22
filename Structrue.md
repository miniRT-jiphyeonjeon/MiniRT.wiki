## miniRT mandatory 구조체 관계도
### 주요 구조체
* **t_mlx**<br>
mlx 정보 저장<br>
* **t_parse**<br>
문자열 파싱(1차 파싱)<br>
* **t_scene**<br>
숫자 파싱(2차 파싱)<br>
* **t_obj_list**<br>
object(sp, pl, cy) 혹은 light를 담기 위한 linked list<br>
![minirt 관계도_man](https://user-images.githubusercontent.com/63245869/162160535-92e1fc74-3fd8-47d1-a622-04f491ad025c.png)

* t_scene, t_obj_list 상세정보
<img width="600" alt="001" src="https://user-images.githubusercontent.com/63245869/160775726-f6a211a8-a49e-4c14-9b33-82b9e904f7b8.png">
<br>