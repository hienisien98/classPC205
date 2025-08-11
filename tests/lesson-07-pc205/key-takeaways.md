# Lesson 07
## DOM
### Relation
- self: node hiện tại
- parent: cha - là node phía trên trực tiếp của node hiện tại
- children: con - là node phía dưới trực tiếp của node hiện tại
- ancestor: tổ tiên - là các node của tầng lớp cao hơn lớp hiện tại
- descendant: hậu duệ - là các node của tầng lớp thấp hơn lớp hiện tại
- sibling: anh em - là các node cùng cấp với node hiện tại
- following: theo sau - gồm các node ở phía bên tay phải của node hiện tại (KHÔNG lấy những thằng con của node hiện tại)
- preceding: phía trước - gồm các node ở phía bên tay trái của node hiện tại (trừ các node ancestor)
- following-sibling : anh em phía sau - lấy các node cùng cấp bên tay phải nhưng ko lấy các node của các node cùng cấp
- preceding-sibling : anh em phía trước - lấy các node cùng cấp bên tay phải nhưng ko lấy các node của các node cùng cấp

## XPath
### Advance methods
- wildcard: * - cú pháp //*[@id...] - lấy tất cả các thẻ
- chứa thuộc tính: 
    - vd: <div class="container" id="ancestor" checked>...</>
    - lấy xpath bằng cú pháp //*[@checked]
- and và or: 
    - Đối với and thì các điều kiện đều phải thỏa
        - vd: <div class="form-group" id="parent"></>
        - lấy xpath and bằng cú pháp //div[@class='form-group' and @id='parent']
    - Đối với or thì 1 trong các điều kiện thỏa là được
        - vd: <div class="form-group" id="parent"></>
        - lấy xpath and bằng cú pháp //div[@class='form-group' or @id='parent']
- innerText: - cú pháp //label[text()='Email']
- normalize-space: sử dụng để get text nhưng sẽ bỏ khoảng trắng ở đầu và cuối đi - cú pháp //label[normalize-space()='Email']
- contains: dùng để lấy 1 đoạn giá trị trong 1 cụm
    - vd: <h1 id="self">User Registration : 21:07</>
    - lấy xpath bằng cú pháp //h1[contains(text(),'User Registration')]
    - vd: <label for="username" id="...."></>
    - lấy xpath bằng cú pháp //label[contains(@for,'username')]
- starts-with: tương tự contains nhưng bắt đầu bằng từ ..
- vd: <h1 id="self">User Registration : 21:07</>
    - lấy xpath bằng cú pháp //h1[starts-with(text(),'User')]
    - vd: <label for="username" id="...."></>
    - lấy xpath bằng cú pháp //label[starts-with(@for,'user')]
- not: tìm những đoạn ko chứa giá trị được đưa ra

### Axes
        - parent
        - child
        - ancestor
        - descendant
        - following
        - preceding
        - following-sibling
        - preceding-sibling
- Ứng dụng khi thẻ không có các thuộc tính rõ ràng
- cú pháp //tag/relationship::tagname[@attr='value']
- vd: 
        <div class ="from-group" id="parent">
            <label for="username" id="preceding">Username:</label>
- lấy xpath bằng cú pháp //label[@id='preceding']/parent::*