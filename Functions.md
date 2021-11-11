# smart_lerp
```
struct {
    value: float,
    futureValue: float,
    incrementAmount: float,
    set: function(_value) {
        futureValue = _value;
    },
    increment = function() {
        value = lerp(value, futureValue, incrementAmount);
    }
}