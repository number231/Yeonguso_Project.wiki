Welcome to the Yeonguso_Project wiki!

항해일지

1주차:
`import math #사인함수 호출용

velocity1 = float(input('물체의 발사 속도를 입력하세요(단위: m/s) '))
y_start = float(input('물체의 초기 높이를 정해주세요(단위:m, 바닥의 높이는 0이라고 가정) '))
'''if y_start < 0:
    print('ValueError: height cannot be smaller than 0')'''
angle = float(input('물체의 발사 각도를 정해주세요(단위: 도) '))
rad_angle = math.radians(angle) #기본값 지정
g = 9.80665

sin_angle = math.sin(rad_angle)
cos_angle = math.cos(rad_angle)
v_x = velocity1 * cos_angle #초기 x축방향 속도
v_y = velocity1 * sin_angle #초기 y축방향 속도
t = 2 * v_y / g + math.sqrt(2 * y_start / g) #바닥도달속도
y_final = 2 * v_x * v_y / g +   # y축도달거리
print('물체가 바닥에 떨어지는 시간:', t, 's')`

위와 같이 MVP 제작 - 포물선의 기본적인 값들 지정

2주차 - 위의 MVP를 class 형식으로 바꿈
`
import math
class pomulsun:
    g = 9.80665
    def __init__(self, velocity_start, angle, y_start = 0):#velocity_start = 시작 속도, angle = 발사 각도, y_start = 발사 높이, 미입력시 0)
        self.v_start = float(velocity_start) #단위 : m/s
        self.r_angle = float(math.radians(angle)) #단위 : rad
        self.y_start = float(y_start) #단위: m
        self.v_y = self.v_start * math.sin(self.r_angle)
        self.v_x = self.v_start * math.cos(self.r_angle)
    def bottom_arrival_time(self):
        return 2 * self.v_y / g + math.sqrt(2 * self.v_start / g)
    def y_axis_arrival_dist(self):
        return self.v_x * 2 * self.v_y / g + math.sqrt(2 * self.v_start / g)`

3주차 - 위의 클래스 형식 mvp를 이용하여 분산형 그래프 및 추세선 그림, 포물선의 기본적인 값들 통

`import matplotlib.pyplot as plt
import numpy as np
import math
class pomulsun_gurigi:    
    def __init__(self, v_start, angle, y_start = 0):#v_start = 시작 속도, angle = 발사 각도, y_start = 발사 높이, 미입력시 0)
        self.v_start = float(v_start) #단위 : m/s
        self.r_ang = float(math.radians(angle)) #단위 : rad
        self.y_start = float(y_start) #단위: m
        self.v_y = self.v_start * math.sin(self.r_ang)
        self.v_x = self.v_start * math.cos(self.r_ang)
        self.t = 0
        self.g = 9.80665
    def draw(self):
        fig = plt.figure()
        ax = fig.add_subplot(1,1,1) #1행 1열의 1번째 그래프
        x = list()
        y = list()
        while self.t >= 0:
          ab = self.v_x * self.t
          cd = self.v_y * self.t + self.y_start - 0.5 * self.g * self.t **2
          x.append(ab)
          y.append(cd)
          self.t += 0.02
          if cd < 0:
            break
        ax.scatter(x, y, marker='.', color='R')
        fig = plt.figure()
        ax.plot(x, y, color = 'teal')
        print('도달 거리는 약', round(self.t*self.v_x,2), 'm입니다')
        print('도달하는데 걸린 시간은 약',round(self.t,2), '초입니다')
        print('최고 도달 높이는 약', round(self.v_y ** 2 / 2 / self.g , 2), 'm입니다')
        plt.show()
pg = pomulsun_gurigi(float(input( '시작 속도(m/s): ')),float(input('발사 각도( °): ')), float(input('발사 높이( m ): ')))
pg.draw()`