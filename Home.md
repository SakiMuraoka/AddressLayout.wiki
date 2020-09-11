Welcome to the AddressLayout wiki!

# 規格
名前の区切りは[,]区切り


### 封筒タイプ
* id: Int
* envelopeTypeName: String
* image: Image

### Log
* id: Int
* sender: Information
* receiver: Information
* envelopeType: String
* dates: Dates

### Information
address: Address
name: String

### Dates
year: Int
month: Int
date: Int

### Address
prefecture: String
city: String
number1: Int
number2: Int
number3: Int
building: String
roomNumber: Int
