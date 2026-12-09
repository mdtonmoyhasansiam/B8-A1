# Type Narrowing in TypeScript: typeof, instanceof ও in Operator

## Introduction

TypeScript-এ কোনো variable একাধিক type-এর হতে পারে। কিন্তু কোডের নির্দিষ্ট অংশে সেটি ঠিক কোন type-এর, তা নিশ্চিত হওয়া প্রয়োজন। Type Narrowing হলো এমন একটি প্রক্রিয়া, যার মাধ্যমে condition পরীক্ষা করে TypeScript কোনো variable-এর সম্ভাব্য type-কে আরও নির্দিষ্ট করে।

## Detailed Explanation with Code Examples

`typeof` primitive value-এর type যাচাই করতে ব্যবহৃত হয়। যেমন string ও number আলাদা করে কাজ করা যায়।

```ts
function showValue(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }

  return value.toFixed(2);
}
```

এখানে `typeof` পরীক্ষা করার পর TypeScript বুঝতে পারে `if` অংশে `value` একটি string এবং অন্য অংশে number।

`instanceof` দিয়ে কোনো object নির্দিষ্ট class-এর instance কি না যাচাই করা যায়।

```ts
class Dog {
  bark() {
    return "Woof!";
  }
}

function makeSound(animal: Dog | Date) {
  if (animal instanceof Dog) {
    return animal.bark();
  }

  return animal.toDateString();
}
```

`in` operator দিয়ে কোনো object-এর মধ্যে নির্দিষ্ট property আছে কি না পরীক্ষা করা যায়।

```ts
type Admin = { name: string; role: string };
type Customer = { name: string; purchaseCount: number };

function describe(user: Admin | Customer) {
  if ("role" in user) {
    return user.role;
  }

  return user.purchaseCount;
}
```

## Conclusion

Type Narrowing কোডকে নিরাপদ ও নির্ভুল করতে সাহায্য করে। `typeof` primitive type, `instanceof` class instance এবং `in` object-এর property যাচাইয়ে কাজে লাগে। এগুলো ব্যবহার করলে অপ্রয়োজনীয় type error কমে এবং TypeScript-এর type checking-এর সুবিধা ভালোভাবে পাওয়া যায়।