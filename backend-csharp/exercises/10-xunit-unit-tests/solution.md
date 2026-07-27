# Đáp án 10

```csharp
public interface IClock { DateTime UtcNow { get; } }
public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body, CancellationToken ct = default);
}

public sealed class PriceCalculator
{
    public decimal LineTotal(decimal unitPrice, int qty) => unitPrice * qty;
    public decimal OrderTotal(IEnumerable<(decimal UnitPrice, int Qty)> lines)
        => lines.Sum(l => LineTotal(l.UnitPrice, l.Qty));
}

public sealed class PriceCalculatorTests
{
    [Fact]
    public void OrderTotal_sums_lines()
    {
        var sut = new PriceCalculator();
        Assert.Equal(400m, sut.OrderTotal([(100m, 2), (200m, 1)]));
    }

    [Theory]
    [InlineData(0, 0)]
    [InlineData(1, 100)]
    [InlineData(3, 300)]
    public void LineTotal_cases(int qty, int expected)
        => Assert.Equal(expected, new PriceCalculator().LineTotal(100m, qty));
}

public sealed class OrderServiceTests
{
    [Fact]
    public async Task Place_sends_email_once()
    {
        var email = new Mock<IEmailSender>();
        var clock = new Mock<IClock>();
        clock.Setup(c => c.UtcNow).Returns(new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc));

        var sut = new OrderService(/* deps */, email.Object, clock.Object);
        await sut.PlaceAsync(/* cmd */, CancellationToken.None);

        email.Verify(e => e.SendAsync(
            It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
            Times.Once);
    }
}
```

**Không mock DbContext:** Moq không mô phỏng SQL/constraint/transaction; query LINQ phức tạp dễ “pass giả”. Dùng SQLite/Testcontainers hoặc test integration.
