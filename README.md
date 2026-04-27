# Phan 1 - Phan tich logic Data Binding

## 1. Vi sao ten cua hang bi luu la `null`?

Trong model `RestaurantProfile`, thuoc tinh ten cua hang duoc khai bao la:

```java
private String name;
```

Khi submit form, Spring Data Binding se doc cac request parameter va map vao object dua tren ten property. Nghia la neu muon gan gia tri vao field `name`, input HTML phai co:

```html
name="name"
```

Nhung ma HTML hien tai lai viet:

```html
<input type="text" name="restaurantName" />
```

Spring se tim property tuong ung voi `restaurantName`, tuc la tim setter dang:

```java
setRestaurantName(...)
```

Trong class `RestaurantProfile` khong co field `restaurantName` va cung khong co setter tuong ung, nen Spring khong bind duoc gia tri nay vao object.

Ket qua:

```java
profile.getName()
```

tra ve `null`.

## 2. Vi sao checkbox `active` kieu boolean khong hoat dong dung?

Trong model, trang thai mo/dong cua hang duoc khai bao la:

```java
private boolean active;
```

Kieu `boolean` chi nen nhan cac gia tri hop le nhu:

```text
true / false
on / off
yes / no
1 / 0
```

Nhung form hien tai lai gui:

```html
<input type="checkbox" name="active" value="MO_CUA" />
```

Khi checkbox duoc tick, request gui len backend se la:

```text
active=MO_CUA
```

Gia tri `MO_CUA` khong phai gia tri boolean chuan, nen Spring khong the convert chinh xac sang `boolean`. Vi vay viec bind co the bi loi hoac cho ket qua khong dung logic.

Ngoai ra, checkbox trong HTML co mot dac diem quan trong: neu checkbox khong duoc tick thi trinh duyet se khong gui parameter do len server. Nghia la neu chu quan khong tick `active`, request se khong co field `active`.

De Spring xu ly dung ca hai truong hop tick va khong tick, nen viet checkbox nhu sau:

```html
<input type="hidden" name="_active" value="on" />
<input type="checkbox" name="active" value="true" />
```

Trong do:

- `name="active"` trung voi field `private boolean active`.
- `value="true"` la gia tri boolean hop le khi checkbox duoc tick.
- `name="_active"` la marker giup Spring nhan biet checkbox co ton tai tren form, tu do bind `false` khi checkbox khong duoc tick.

## Ket luan

Loi xay ra vi ten input trong form HTML khong trung voi ten field trong model va checkbox boolean dung sai gia tri `value`.

De Spring Data Binding hoat dong dung, cac input can co `name` trung voi property trong class `RestaurantProfile`:

```java
private String name;
private String phone;
private boolean active;
```

Tuong ung voi HTML:

```html
<input type="text" name="name" />
<input type="text" name="phone" />
<input type="hidden" name="_active" value="on" />
<input type="checkbox" name="active" value="true" />
```
"# ExSS08_1" 
