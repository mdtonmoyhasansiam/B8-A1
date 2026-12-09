# Type Alias ও Interface: TypeScript-এ পার্থক্য এবং সঠিক ব্যবহার

## Introduction

TypeScript-এ `type` alias এবং `interface`—দুটিই কোনো ডেটার গঠন বা type নির্ধারণ করতে ব্যবহৃত হয়। প্রথম দেখায় এদের কাজ প্রায় একই মনে হলেও কিছু গুরুত্বপূর্ণ পার্থক্য আছে। সঠিক পরিস্থিতিতে সঠিকটি বেছে নিলে কোড আরও পরিষ্কার ও রক্ষণাবেক্ষণযোগ্য হয়।

## Detailed Explanation with Code Examples

`interface` সাধারণত object-এর structure নির্ধারণে ব্যবহৃত হয়। এটি `extends` ব্যবহার করে অন্য interface থেকে বৈশিষ্ট্য নিতে পারে। একই নামের interface একাধিকবার ঘোষণা করলে TypeScript সেগুলোকে একত্র করতে পারে—এটিকে declaration merging বলে।

```ts
interface User {
  name: string;
  age: number;
}

interface Admin extends User {
  role: string;
}

const admin: Admin = {
  name: "Siam",
  age: 20,
  role: "Editor"
};
```

অন্যদিকে, `type` alias দিয়ে object-এর পাশাপাশি union, intersection, primitive এবং tuple type-ও তৈরি করা যায়।

```ts
type Status = "pending" | "success" | "failed";

type UserInfo = {
  name: string;
  email: string;
};

type AdminInfo = UserInfo & {
  role: string;
};
```

এখানে `Status` শুধু নির্দিষ্ট তিনটি string গ্রহণ করবে। `&` দিয়ে `UserInfo` ও অতিরিক্ত `role` একত্র করা হয়েছে।

## Conclusion

Object-এর structure তৈরি এবং সহজে extend করার জন্য `interface` ভালো পছন্দ। আর union, intersection বা একাধিক ধরনের type প্রকাশ করতে `type` বেশি নমনীয়। তবে দুটিই অনেক ক্ষেত্রে ব্যবহারযোগ্য; প্রকল্পের প্রয়োজন ও দলের coding convention অনুযায়ী নির্বাচন করা উচিত।