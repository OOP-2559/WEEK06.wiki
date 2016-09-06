#การสืบทอดคลาส
Inheritance ทำให้เราสามารถสร้าง class ใหม่ เพื่อขยายความสามารถของคลาสที่มีอยู่ โดยใช้คลาสที่มีอยู่เป็น Base class<br>
เมื่อทำการ inheritance มาแล้ว จะได้คลาสที่เรียกว่า Derived class<br>
ใน Derived class สามารถเข้าถึงสมาชิกได้ทั้งของ Base class และของตัวมันเอง<br> (ขึ้นอยู่กับการกำหนดระดับการเข้าถึง (access level) ใน base class ด้วย)<br>
อาจพูดได้ว่า derived class คือส่วนขยายของ base class<br>
อย่างไรก็ตาม derived class ไม่สามารถขจัดสิ่งที่ base class นิยามไว้

##การสืบทอดคลาส



```Csharp 
public class Stock     
{               
    decimal currentPrice;        // private field เก็บข้อมูลอย่างเดียว ผู้ใช้จากภายนอกจะไม่เห็น
    public decimal CurrentPrice  // public properties ทำหน้าที่ติดต่อกับโลกภายนอก
    {
        get { return currentPrice;}
        set { currentPrice = value;}
    }
}

// get{  } และ set{  } เรียกว่า accessor

```