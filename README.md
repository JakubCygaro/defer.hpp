# Defer

A simple header-only libarry for C++ that adds a DEFER macro that can be used for deferring instructions.

## Example
```cpp
struct Zbyszek {
    int majonez {};
    Zbyszek(int s)
        : majonez(s) { };
    void print_majonez() const
    {
        std::printf("majonez: %d\n", this->majonez);
    }
    ~Zbyszek()
    {
        std::printf("zbychu destroyed\n");
    }
};

void borrow_zbychu(const Zbyszek& z)
{
    z.print_majonez();
}

int main(void)
{
    DEFER(
        std::printf("deferred\n");
    );
    Zbyszek* z = new Zbyszek(69);
    Zbyszek* z2 = new Zbyszek(420);
    DEFER(delete z);
    DEFER(delete z2);
    borrow_zbychu(*z);
    z2->print_majonez();
}
```

Program output:
```
majonez: 69
majonez: 420
zbychu destroyed
zbychu destroyed
deferred
```
