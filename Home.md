枚举类

from enum import Enum,unique

ClassName = Enum('ClassName',('member1','member2','member3'))

for name,member in ClassName.__members__items():
    print(name,'->',member,'->',member.value)




