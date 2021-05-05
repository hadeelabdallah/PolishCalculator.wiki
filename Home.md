# TDD - PolishCalculator wiki!

This wiki was created as a reference for the TDD tutorial of [udemy course](https://www.udemy.com/course/learn-test-driven-development-in-java/)

Polish Calculator example: 3 4 + result should be 7

## TDD Cycle
1. Red - create tests that fail
2. Green - Make tests pass
3. Refactor - refactor code and tests to a better state

### The following commits reflects the basic steps in the TDD cycle:
1. [RED - added the first failing test](https://github.com/hadeelabdallah/PolishCalculator/commit/088adf6f9c2414484cc6be8bdcd07fc4b56ba785)
2. [GREEN - Fixed the first failed test](https://github.com/hadeelabdallah/PolishCalculator/commit/5171be3a8a5e29c27b8fc33c68689e0d73c19f0f)
3. [REFACTOR - refactored test and extracted common code in the setup method](https://github.com/hadeelabdallah/PolishCalculator/commit/afa7a4c5ba37574ff0d83aff2a232297bbfaaa5c)

## SOLID
1. Single responsibility: Every class should have a single responsibility and all responsibilities should be en.tirely encapsulated by the class, high cohesion.
2. Open closed principle: class should be open for extension closed for modification.
3. Liskov substitution: if we have two classes A and B, A is a subtype of B then Objects of type B maybe replaced with objects of type A.
4.Interface segregation: prefer smaller interfaces to larger ones.
5. Dependency Inversion: High level class should depend on the abstractions of low level classes instead of the classes themselves.

## Test Principles (FIRST)
1. Fast.
2. Independent.
3. Repeatable (runs the same on all environments).
4. Self-Validating.
5. Timely (before developing the code).

## TDD Anti-Patterns
1. Singleton.
2. Create the world: too much dependencies to run a test or testing too much together.
3. Completely mocked.
4. Exceptional test.
5. Usually passes.
6. One big test.
7. Slow tests.
8. Second class test: tests are as important as the code.


