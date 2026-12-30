---
title: lazy
---

<Intro>

`lazy` به شما اجازه می‌دهد بارگذاری کد کامپوننت را تا زمانی که برای اولین بار رندر می‌شود به تعویق بیندازید.

```js
const SomeComponent = lazy(load)
```

</Intro>

<InlineToc />

---

## مرجع {/*reference*/}

### `lazy(load)` {/*lazy*/}

`lazy` را بیرون از کامپوننت‌هایتان صدا بزنید تا یک کامپوننت React با بارگذاری تنبل (lazy-loaded) تعریف کنید:

```js
import { lazy } from 'react';

const MarkdownPreview = lazy(() => import('./MarkdownPreview.js'));
```

[مثال‌های بیشتری را در ادامه ببینید.](#usage)

#### پارامترها {/*parameters*/}

* `load`: تابعی که یک [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) یا یک *thenable* دیگر (آبجکتی شبیه Promise که متد `then` دارد) برمی‌گرداند. React تابع `load` را تا اولین باری که تلاش می‌کنید کامپوننت برگشتی را رندر کنید صدا نمی‌زند. بعد از اینکه React برای اولین بار `load` را صدا زد، منتظر resolve شدن آن می‌ماند و سپس `.default` مقدار resolveشده را به‌عنوان یک کامپوننت React رندر می‌کند. هم Promise برگشتی و هم مقدار resolveشده‌ی آن کش می‌شوند، پس React تابع `load` را بیش از یک بار صدا نمی‌زند. اگر Promise رد (reject) شود، React دلیل رد شدن را `throw` می‌کند تا نزدیک‌ترین Error Boundary آن را مدیریت کند.

#### مقدار برگشتی {/*returns*/}

`lazy` یک کامپوننت React برمی‌گرداند که می‌توانید در درخت خود رندر کنید. تا زمانی که کد کامپوننت lazy هنوز در حال بارگذاری است، تلاش برای رندر آن باعث *suspend* شدن می‌شود. از [`<Suspense>`](/reference/react/Suspense) استفاده کنید تا در حین بارگذاری، یک نشانگر بارگذاری نمایش داده شود.

---

### تابع `load` {/*load*/}

#### پارامترها {/*load-parameters*/}

`load` هیچ پارامتری دریافت نمی‌کند.

#### مقدار برگشتی {/*load-returns*/}

باید یک [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) یا یک *thenable* دیگر (آبجکتی شبیه Promise که متد `then` دارد) برگردانید. این مقدار باید در نهایت به آبجکتی resolve شود که ویژگی `.default` آن یک نوع کامپوننت معتبر React باشد، مثل یک تابع، کامپوننت [`memo`](/reference/react/memo) یا کامپوننت [`forwardRef`](/reference/react/forwardRef).

---

## کاربرد {/*usage*/}

### بارگذاری تنبل کامپوننت‌ها با Suspense {/*suspense-for-code-splitting*/}

معمولاً کامپوننت‌ها را با دستور ایستای [`import`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) وارد می‌کنید:

```js
import MarkdownPreview from './MarkdownPreview.js';
```

برای به تعویق انداختن بارگذاری کد این کامپوننت تا اولین رندر آن، این import را با کد زیر جایگزین کنید:

```js
import { lazy } from 'react';

const MarkdownPreview = lazy(() => import('./MarkdownPreview.js'));
```

این کد به [`import()` پویا](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) متکی است که ممکن است به پشتیبانی bundler یا فریم‌ورک شما نیاز داشته باشد. استفاده از این الگو مستلزم آن است که کامپوننت lazy که وارد می‌کنید با export پیش‌فرض (`default`) صادر شده باشد.

حالا که کد کامپوننت شما هنگام نیاز بارگذاری می‌شود، باید مشخص کنید در حین بارگذاری چه چیزی نمایش داده شود. برای این کار می‌توانید کامپوننت lazy یا هر یک از والدهای آن را داخل یک مرز [`<Suspense>`](/reference/react/Suspense) قرار دهید:

```js {1,4}
<Suspense fallback={<Loading />}>
  <h2>Preview</h2>
  <MarkdownPreview />
</Suspense>
```

در این مثال، کد `MarkdownPreview` تا زمانی که تلاش نکنید آن را رندر کنید بارگذاری نمی‌شود. اگر `MarkdownPreview` هنوز بارگذاری نشده باشد، `Loading` به جای آن نمایش داده می‌شود. تیک چک‌باکس را بزنید و امتحان کنید:

<Sandpack>

```js src/App.js
import { useState, Suspense, lazy } from 'react';
import Loading from './Loading.js';

const MarkdownPreview = lazy(() => delayForDemo(import('./MarkdownPreview.js')));

export default function MarkdownEditor() {
  const [showPreview, setShowPreview] = useState(false);
  const [markdown, setMarkdown] = useState('Hello, **world**!');
  return (
    <>
      <textarea value={markdown} onChange={e => setMarkdown(e.target.value)} />
      <label>
        <input type="checkbox" checked={showPreview} onChange={e => setShowPreview(e.target.checked)} />
        Show preview
      </label>
      <hr />
      {showPreview && (
        <Suspense fallback={<Loading />}>
          <h2>Preview</h2>
          <MarkdownPreview markdown={markdown} />
        </Suspense>
      )}
    </>
  );
}

// Add a fixed delay so you can see the loading state
function delayForDemo(promise) {
  return new Promise(resolve => {
    setTimeout(resolve, 2000);
  }).then(() => promise);
}
```

```js src/Loading.js
export default function Loading() {
  return <p><i>Loading...</i></p>;
}
```

```js src/MarkdownPreview.js
import { Remarkable } from 'remarkable';

const md = new Remarkable();

export default function MarkdownPreview({ markdown }) {
  return (
    <div
      className="content"
      dangerouslySetInnerHTML={{__html: md.render(markdown)}}
    />
  );
}
```

```json package.json hidden
{
  "dependencies": {
    "immer": "1.7.3",
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "remarkable": "2.0.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

```css
label {
  display: block;
}

input, textarea {
  margin-bottom: 10px;
}

body {
  min-height: 200px;
}
```

</Sandpack>

این دمو با یک تأخیر مصنوعی بارگذاری می‌شود. دفعه‌ی بعد که تیک چک‌باکس را بردارید و دوباره بزنید، `Preview` کش شده است و حالت بارگذاری وجود نخواهد داشت. برای دیدن دوباره‌ی حالت بارگذاری، روی «Reset» در سندباکس کلیک کنید.

[درباره‌ی مدیریت حالت‌های بارگذاری با Suspense بیشتر بدانید.](/reference/react/Suspense)

---

## عیب‌یابی {/*troubleshooting*/}

### state کامپوننت `lazy` من به‌طور غیرمنتظره ریست می‌شود {/*my-lazy-components-state-gets-reset-unexpectedly*/}

کامپوننت‌های `lazy` را *داخل* کامپوننت‌های دیگر تعریف نکنید:

```js {4-5}
import { lazy } from 'react';

function Editor() {
  // 🔴 Bad: This will cause all state to be reset on re-renders
  const MarkdownPreview = lazy(() => import('./MarkdownPreview.js'));
  // ...
}
```

در عوض، همیشه آن‌ها را در سطح بالای ماژول خود تعریف کنید:

```js {3-4}
import { lazy } from 'react';

// ✅ Good: Declare lazy components outside of your components
const MarkdownPreview = lazy(() => import('./MarkdownPreview.js'));

function Editor() {
  // ...
}
```
