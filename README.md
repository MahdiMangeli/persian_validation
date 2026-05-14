# نحوه نصب
نحوه نصب با npm 
```bash
npm i persion-validation
```
 نحوه نصب با cdn
 ```html
 <script type="module" src="/src/main.jsx"></script>
```

برای نصب به صورت دانلودی، کافیه فایل persianValidation.js از مخزن دانلود کنید و به فایل html مورد نظر لینک کنید به صورت زیر
```html
 <script type="module" src="/src/main.jsx"></script>
```

#نحوه استفاده 
```javascript
import {module_name}from"persian_validation";
```
مثال وارد کردن تابع validateImageExtension که وظیفه برسی کردن فرمت فایل عکسی را دارد که اگر فرمت فایل ["png","jpg"] true بر میکرداند در غیر این صورت false
```javascript
import{validateImageExtension} from "persian_validation";
validateImageExtension("logo.png"); //true
validateImageExtension("logo.svg"); //false
```
  <table>
    <thead>
      <tr>
        <th>توابع</th>
        <th>توضیحات</th>
      </tr>
    </thead>
    <tbody>
      <tr dir="rtl">
        <td>validateImageExtention</td>
        <td>وظیفه برسی کردن فرمت فایل عکسی را دارد اگر فرمت فایل ["png","jpg"]باشه true بر میگرداند د غیر این صورت false</td>
      </tr>
    </tbody>
  </table>
