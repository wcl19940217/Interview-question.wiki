Welcome to the Interview-question wiki!
笔试题： 某次战役中，为便于信息交互，我军侦察部门将此次战役的关键高地坐标设定为（x=0，y=0）并规定，每向东增加100米，x加1，每向北增加100米，y加1。同时，我军情报部门也破译了敌军向坦克发送的指挥信号，其中有三种信号（L,R,M）用于控制坦克的运动，L 和 R 分别表示使令坦克向左、向右转向，M 表示令坦克直线开进100米，其它信号如 T 用于时间同步，P 用于位置较准。 一日，我军侦察兵发现了敌军的一辆坦克，侦察兵立即将坦克所在坐标（P, Q）及坦克前进方向（W：西，E：东，N：北，S：南）发送给指挥部，同时启动信号接收器，将坦克接收到的信号实时同步发往指挥部，指挥部根据这些信息得以实时掌控了该坦克的位置，并使用榴弹炮精准地击毁了该坦克。   请设计合理的数据结构和算法，根据坦克接收到的信号，推断出坦克所在的位置。 设计时请考虑可能的扩展情况，并体现出您的设计风格。 编码时请注重代码规范，并编写足够的单元测试。   假设，坦克坐标为（11，39）运行方向为 W，当收到以下信号 “MTMPRPMTMLMRPRMTPLMMTLMRRMP” 后，其位置应该为（9，43），运行方向为 E

import datetime
import time


#判断执行时间
def logger(cls):
    def wrapper(*args,**kwargs):
        timestart = datetime.datetime.now()
        ret = cls(*args,**kwargs)
        time.sleep(2)
        durtion = (datetime.datetime.now() - timestart)
        print('{} token {}s'.format(cls.__name__,durtion.total_seconds()))
        return ret
    return wrapper

@logger
class Tank:
    d = {'WL': 'S', 'WR': 'N', 'SL': 'E', 'SR': 'W', 'EL': 'N', 'ER': 'S', 'NL': 'W', 'NR': 'E'}
    def __init__(self,x,y,direction):
        self.x = x
        self.y = y
        self.direction = direction

    #判断信号信息，由于T命令坦克不移动和不调整方向，所以暂不做处理。
    def message(self,msg):
        for i in msg:
            if i == 'M':
                self.move()
            elif i in ['L','R']:
                self.turn(i)
            elif i == 'P':
                self.unchanged()

        return (self.x,self.y,self.direction)

    #坦克移动
    def move(self):
        if self.direction in ['E','W']:
            if self.direction == 'E':
                self.x += 1
            elif self.direction == 'W':
                self.x -= 1
        elif self.direction in ['N','S']:
            if self.direction == 'N':
                self.y += 1
            elif self.direction == 'S':
                self.y -= 1

    #坦克调整方向
    def turn(self,i):
        self.direction = self.d[self.direction + i]

    #位置校准
    def unchanged(self):
        print (((self.x,self.y),self.direction))

if __name__ == '__main__':

    t = Tank(11,39,'W')
    msg = 'MTMPRPMTMLMRPRMTPLMMTLMRRMP'
    print(t.message(msg))
