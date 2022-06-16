### Generic objects

   At this moment Forger doesn't work properly with generic objects (`ISomeInterface<T>`). I'm going to add this in the closest release;

### Faking of methods
   I don't guarantee methods forgery. Forger should work with interfaces, but  classes are not welcome here) If you want to fake services, I recommend using of something like [ts-mockito](https://github.com/NagRock/ts-mockito). Probably I'll implement an appropriate mechanisms, but I don't think it is really important at the moment;