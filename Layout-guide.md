
## **Layout guide - thêm một màn** 💻💻💻
Đa số các màn của app sẽ được vào từ sidebar, nên mày cần thêm màn vào danh sách sidebar(trong android cái này gọi là **drawer**).    
Danh sách drawer được cấu thành từ hai chỗ:
+ ```res/navigation/mobile_navigation.xml```
<p align="center">
<img src="https://github.com/D-an-gang/Heko/assets/63735689/cfd715c5-3ac9-4322-bbef-c826ad98fc3a" width="600px" />
<p/>
<br/>
Bấm vào nút hình đt có dấu cộng xanh thể thêm fragment hoặc edit trong code.  


+ ```MainActivity```
<p align="center">
<img src="https://github.com/D-an-gang/Heko/assets/63735689/36af125d-238a-4ed9-b73d-5ac8e2ee3549" width="600px" />
<p/>
Chỗ này liệt kê ra hết các Fragment với drawer rồi build nó nghĩa là mày bấm vào nút tượng trưng cho nó trên layout thì nó sẽ render ra Fragment đấy.<br>


__Tất cả các hoạt động mở từ sidebar phải là Fragment, vì đơn giản là mày chỉ đang chuyển mảnh layout trên activity hiện tại chứ không chuyển activity__  


+ Trong thư mục UI, setup Fragment và Viewmodel (viewmodel là file mày setup livedata model, chưa biết thì đọc doc Android)  

![image](https://github.com/D-an-gang/Heko/assets/63735689/92b7f37f-a2f7-4d0a-8090-1a6711f3002d)  
===
Vì đây là Fragment chứ không phải activity nên bất cứ khi nào mày dùng API liên quan đến activity thì phải dùng hàm ```getActivity()``` để nhận lại activity đang host cái fragment đấy  
![image](https://github.com/D-an-gang/Heko/assets/63735689/30eb6520-c174-4aec-b9a0-625dfce5d7f5)

UItool là class helper tự tạo, nhưng mà nó ngăn hơn toast.maketext một tí, nhưng ý tao nói vẫn là thế ☠️☠️☠️

===
để tự end một fragment:  

![image](https://github.com/D-an-gang/Heko/assets/63735689/ff55813b-0f75-4acc-ae8d-8ffc80b4755f)  
Đại loại là như thế đó sơn ạ


 






