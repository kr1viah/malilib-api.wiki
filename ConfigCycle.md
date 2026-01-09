# ConfigCycle

ConfigCycle is a class that makes enum/cycle configs easier. There are 2 types.

## EnumBackedCycleConfig

Use this if you have an `enum` class that you want to make an option.

For example:
```java
public static final ConfigCycle<SomeEnum> CYCLE_CONFIG = new Builder<>("Cycle Config", SomeEnum.class)
		.displayNameProvider(someEnum -> someEnum.name().toLowerCase(Locale.ROOT))
		.build();

public static enum SomeEnum {
	OPTION_ONE,
	OPTION_TWO,
}
```
This would create a new cycle config with the name Cycle Config, with the enum SomeEnum.class, and with a display name provider.

## ArrayBackedCycleConfig

TODO