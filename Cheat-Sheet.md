This page contains short code snippets that demonstrate AutoFixture features.

### String generation

#### Without settings example

```typescript
   const text = Forger.create<string>();
   // &3rg5T/]0l
```

#### Set custom length of a string

Default length is 10, but you can set any value you want

```typescript
   const text = Forger.create<string>({stringLength: 20});
   // w!;a0/mVbsqS5rTOc|G-
```

#### Exclude special symbols from a string

By default special symbols(~!@#$%^&*()_+-=[]\{}|;:'",./<>?) are included into generated string, but you can forbid that

```typescript
   const text = Forger.create<string>({stringSpecial: false});
   // fXaM8rCib3
```

#### Exclude numbers from a string

By default numbers are included into generated string, but you can forbid that

```typescript
   const text = Forger.create<string>({stringNumbers: false});
   // !(}I@gGMUB
```

#### Exclude lowercase from a string

By default lowercase letters are included into generated string, but you can forbid that

```typescript
   const text = Forger.create<string>({stringLowCase: false});
   // ?7CJ0\35-"
```

#### Exclude uppercase from a string

By default uppercase letters are included into generated string, but you can forbid that

```typescript
   const text = Forger.create<string>({stringLowCase: false});
   // %0g35cu19h
```

### Number generation

#### Setting the maximum value for numbers

By default maximum value is 1000, but you can set any value you want

```typescript
   const text = Forger.create<number>({numberMax: 10});
   // 7
```

#### Setting the minimum value for numbers

By default minimum value is 1, but you can set any value you want

```typescript
   const text = Forger.create<number>({numberMin: 100});
   // 722
```

#### Setting whether numbers are fractional

By default numbers aren't fractional, but you can change it

```typescript
   const text = Forger.create<number>({numberFloat: true});
   // 195.84581602928762
```

### Date generation

#### Setting minimum date

By default minimum date is 1/1/2000, but you can set any value you want

```typescript
   const text = Forger.create<Date>({dateMin: new Date(2022,0,1)});
   // 2340-09-03T08:53:21.477Z
```

#### Setting maximum date

By default maximum date is 1/1/4000, but you can set any value you want

```typescript
   const text = Forger.create<Date>({dateMax: new Date(2020,0,1)});
   // 2012-02-01T02:53:27.420Z
```

### Arrays generation

By default the length of arrays is 3, but you can set any value you want

```typescript
   const text = Forger.create<number[]>({arrayLength: 6});
   // [ 543, 304, 502, 383, 734, 77 ]
```

#### Settings combibation

The create() takes object of type [SpoofSettings](https://github.com/artstesh/forger/blob/main/src/models/spoof.settings.ts), so you can combine sttings as you like