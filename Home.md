Welcome to the AddressLayout wiki!

# 規格
## 仕様
名前の区切りは[,]区切り

## データ定義
### 封筒タイプ
* id: Int
* envelopeTypeName: String
* iconImageName: String
* previewImageName: String
* previewReverseImageName: String

### Log
* id: Int
* sender: Information
* receiver: Information
* envelopeType: String
* dates: Dates

### Information
* address: Address
* name: String
* isOrganization: Bool

### Dates
* year: Int
* month: Int
* date: Int

### Address
* zipcode: Int
* prefecture: String
* city: String
* region: String
* number1: Int
* number2: Int
* number3: Int
* building: String
* roomNumber: Int
