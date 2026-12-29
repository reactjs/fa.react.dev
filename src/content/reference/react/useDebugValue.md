---
title: useDebugValue
---

<Intro>

`useDebugValue` یک هوک ری‌اکت است که به شما امکان می‌دهد در [React DevTools](/learn/react-developer-tools) به یک هوک سفارشی برچسب اضافه کنید.

```js
useDebugValue(value, format?)
```

</Intro>

<InlineToc />

---

## مرجع {/*reference*/}

### `useDebugValue(value, format?)` {/*usedebugvalue*/}

`useDebugValue` را در سطح بالای [هوک سفارشی](/learn/reusing-logic-with-custom-hooks) خود فراخوانی کنید تا یک مقدار اشکال‌زدایی خوانا نمایش داده شود:

```js
import { useDebugValue } from 'react';

function useOnlineStatus() {
  // ...
  useDebugValue(isOnline ? 'Online' : 'Offline');
  // ...
}
```

[مثال‌های بیشتر را در ادامه ببینید.](#usage)

#### پارامترها {/*parameters*/}

* `value`: مقداری که می‌خواهید در React DevTools نمایش دهید. می‌تواند از هر نوعی باشد.
* **اختیاری** `format`: یک تابع قالب‌بندی. وقتی کامپوننت بررسی می‌شود، React DevTools این تابع را با `value` به‌عنوان آرگومان فراخوانی می‌کند و سپس مقدار قالب‌بندی‌شده‌ی بازگشتی را نمایش می‌دهد. اگر این تابع را مشخص نکنید، خود مقدار اصلی نمایش داده می‌شود.

#### مقدار بازگشتی {/*returns*/}

`useDebugValue` چیزی برنمی‌گرداند.

---

## کاربرد {/*usage*/}

### افزودن برچسب به یک هوک سفارشی {/*adding-a-label-to-a-custom-hook*/}

`useDebugValue` را در سطح بالای [هوک سفارشی](/learn/reusing-logic-with-custom-hooks) خود فراخوانی کنید تا یک مقدار اشکال‌زدایی خوانا برای React DevTools نمایش داده شود:

```js [[1, 5, "isOnline ? 'Online' : 'Offline'"]]
import { useDebugValue } from 'react';

function useOnlineStatus() {
  // ...
  useDebugValue(isOnline ? 'Online' : 'Offline');
  // ...
}
```

این کار باعث می‌شود کامپوننت‌هایی که `useOnlineStatus` را فراخوانی می‌کنند، وقتی آن‌ها را بررسی می‌کنید برچسبی مانند `OnlineStatus: "Online"` داشته باشند:

![اسکرین‌شاتی از React DevTools که مقدار اشکال‌زدایی را نشان می‌دهد](/images/docs/react-devtools-usedebugvalue.png)

بدون فراخوانی `useDebugValue`، فقط داده‌ی زیربنایی (در این مثال، `true`) نمایش داده می‌شد.

<Sandpack>

```js
import { useOnlineStatus } from './useOnlineStatus.js';

function StatusBar() {
  const isOnline = useOnlineStatus();
  return <h1>{isOnline ? '✅ Online' : '❌ Disconnected'}</h1>;
}

export default function App() {
  return <StatusBar />;
}
```

```js src/useOnlineStatus.js active
import { useSyncExternalStore, useDebugValue } from 'react';

export function useOnlineStatus() {
  const isOnline = useSyncExternalStore(subscribe, () => navigator.onLine, () => true);
  useDebugValue(isOnline ? 'Online' : 'Offline');
  return isOnline;
}

function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}
```

</Sandpack>

<Note>

به هر هوک سفارشی مقدار اشکال‌زدایی اضافه نکنید. این کار بیشتر برای هوک‌های سفارشی‌ای ارزشمند است که بخشی از کتابخانه‌های مشترک هستند و ساختار داده‌ی داخلی پیچیده‌ای دارند که بررسی آن دشوار است.

</Note>

---

### به تعویق انداختن قالب‌بندی یک مقدار اشکال‌زدایی {/*deferring-formatting-of-a-debug-value*/}

همچنین می‌توانید یک تابع قالب‌بندی را به‌عنوان آرگومان دوم به `useDebugValue` بدهید:

```js [[1, 1, "date", 18], [2, 1, "date.toDateString()"]]
useDebugValue(date, date => date.toDateString());
```

تابع قالب‌بندی شما <CodeStep step={1}>مقدار اشکال‌زدایی</CodeStep> را به‌عنوان پارامتر دریافت می‌کند و باید یک <CodeStep step={2}>مقدار نمایشی قالب‌بندی‌شده</CodeStep> برگرداند. وقتی کامپوننت شما بررسی می‌شود، React DevTools این تابع را فراخوانی می‌کند و نتیجه‌اش را نمایش می‌دهد.

این کار به شما امکان می‌دهد از اجرای منطق قالب‌بندیِ بالقوه پرهزینه جلوگیری کنید، مگر این‌که کامپوننت واقعاً در حال بررسی باشد. برای مثال، اگر `date` یک مقدار Date باشد، این کار از فراخوانی `toDateString()` روی آن در هر رندر جلوگیری می‌کند.
