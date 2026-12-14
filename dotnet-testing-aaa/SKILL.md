---
name: dotnet-testing-aaa
display-name: Dotnet Testing AAA
description: Применять при написании unit-тестов, интеграционных тестов или при
  проектировании кода с учетом тестируемости. Обязательно для Avalonia и WPF.
---

### Правила (Rules):
- **Паттерн AAA:** Тест должен состоять строго из трех блоков, разделенных пустыми строками: `// Arrange`, `// Act`, `// Assert`. Один тест = одна проверка (логическая).
- **Нейминг:** `MethodName_StateUnderTest_ExpectedBehavior`.
- **Avalonia:** Использовать `Avalonia.Headless.XUnit` для UI-тестов. Запрещено использовать реальные окна. Для ViewModel-тестов мокировать зависимости ViewModel (`NSubstitute`/`Moq`), а не сам ViewModel.
- **WPF:** Тестировать только ViewModel. UI-тесты WPF сложны в CI, поэтому вся логика должна быть вынесена из code-behind во ViewModel.
- **Моки:** Использовать `NSubstitute` или `Moq`. Изолировать файловую систему и время.
  - Для .NET 8+ — `TimeProvider`.
  - Для net48 / netstandard2.0 — `ISystemClock` (Microsoft.Extensions) или собственный интерфейс `IClock`.

### Эталонный код:
```csharp
[Fact]
public async Task CalculateTotal_EmptyCart_ReturnsZero()
{
    // Arrange
    var cart = new ShoppingCart();
    
    // Act
    var result = await cart.CalculateTotalAsync();
    
    // Assert
    Assert.Equal(0m, result);
}
```
