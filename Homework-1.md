Homework for Session 1 was to pick any simple problem that could be solved using TDD.

# Comments

## Jane

[CurrencyConversionRateTest.java#8](https://github.com/mikeabney/pgc/blob/jane/tdd/src/test/java/com/jprusakova/tdd/money/currency/CurrencyConversionRateTest.java#L8)

    public class CurrencyConversionRateTest {
        private CurrencyConverter converter = new CurrencyConverter();
        // ...

This is a potential problem. Having it initialized in the field declaration means the `converter` instance will be reused in all tests. This can have unexpected side effects. Doing this is essentially like using the `@BeforeClass` annotation.