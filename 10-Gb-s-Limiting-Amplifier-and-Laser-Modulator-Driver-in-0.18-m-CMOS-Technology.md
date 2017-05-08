**Abstract:**  
A limiting amplifier incorporates active feedback,inductive peaking,and negative Miller capacitance.Voltage gain is **50dB**,bandwidth is **9.4GHz** while consuming **150mW**.Fabricated in **0.18um CMOS techology**,**1.8V** supply.  
![1](https://github.com/Darlinggzt/Image/blob/master/Limiting%20amplifier%20architecture.png)  
Fig 1.Limiting amplifier architecture    
**1.Amplifier core**  
**1.1 The choice of series n**  
    1.级数越高，GBW（增益带宽积）的限制越小。  
    2.级数越高，功耗也随之增大，且每级降低的增益会积累噪声，使得运放的输入参考噪声增大。  
    3.在GBW和noise之间权衡，通常取n=4。  
    4.级数n的选择也受阶数m的影响。  
![2](https://github.com/Darlinggzt/Image/blob/master/bandwidth.png)  
**1.2 The necessity of introducing interstage feedback technology**  
    1.级数越高，GBW（增益带宽积）的限制越小  
    2.进一步提高信号带宽  
    3.克服3阶增益级自身的增益峰值，保证其幅频特性的平坦度  
![3](https://github.com/Darlinggzt/Image/blob/master/Active%20feedback.png)  
Fig 2.Active feedback architecture  
**1.3 Active Feedback Cell**  
![4](https://github.com/Darlinggzt/Image/blob/master/Active%20feedback%20cell.png)  
Fig 3.Active Feedback Cell    
**Where M7 and M8 partially cancel the effect gate-drain and gate-source capacitors of M1 and M2.**    
![6](https://github.com/Darlinggzt/Image/blob/master/Table%201.png)  
**1.4  The Passive Inductor of Analysis **   
![5](https://github.com/Darlinggzt/Image/blob/master/Analysis%20of%20passive%20inductor.png)  
Fig 4.The Passive Inductor of Analysis  
**2.Reference**  
<https://github.com/Darlinggzt/Blog/blob/master/10%20Gbs%20Limiting%20Amplifier%20and%20Laser%20Modulator%20Driver%20in%200.18-um%20CMOS%20Technology.pdf>
