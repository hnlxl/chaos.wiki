>插入默认值行使得日期连续的方法，目前找到的工具中最方便的是 Excel ，其次是 Oracle 专用函数，再其次是编程，最后是存储过程。

>**关键工具是 Excel 的排序（基于某列的内容为行进行排序）。**

1. 首先插入辅助列（图中 B2 即为插入的辅助列），然后计算出：每个日期（包括现在的和即将插入的），在其之前要插入多少个默认值行。
    1. 通过公式计算现有日期的，（首次填写公式可能导致单元格格式变成“日期”，需要换回“常规”）<br>
      ![excel-continuous-date-1.png](images/excel-continuous-date-1.png)<br>
      > _说明：_ A3-A$1：该行相对第一行的天数差值。ROW(A2)：在其之前有多少行是现有的。结果：在其之前要插入多少个新行
    2. 通过“复制 - 粘贴值”的方式，清除公式保留值
    3. 通过规则填充即将插入的新行的，它们必定是一个连续的序列，且：从0开始；到“最大日期对应的值 - 1”结束<br>
       ![excel-continuous-date-2.png](images/excel-continuous-date-2.png)<br>
2. 然后排序，**选中除第一行外的全部内容**（或者 B1 填 0 然后全选），以“在其之前要插入多少个默认值行”为主要关键字，升序方式。<br>
   ![excel-continuous-date-3.png](images/excel-continuous-date-3.png)<br>
   ![excel-continuous-date-4.png](images/excel-continuous-date-4.png)<br>
   ![excel-continuous-date-5.png](images/excel-continuous-date-5.png)<br>
3. 删除辅助列。
4. 最后，借助自动填充，给插入的空行填充值。*日期列填充连续的日期，其他列填充默认值（其他列的值也可以在第二步排序前进行填充）*。
