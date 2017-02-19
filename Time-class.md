# Types
```clike
typedef uint32_t size_type;
typedef int32_t diff_type;
typedef uint16_t millisecond_type;
typedef uint8_t second_type;
typedef uint8_t minute_type;
typedef uint8_t hour_type;
```

# Constants
```c_cpp
MILLISECONDS_PER_SECOND = 1000
SECONDS_PER_MINUTE = 60
MINUTES_PER_HOUR = 60
HOURS_PER_DAY = 24
MAX_MILLISECONDS = 999
MAX_SECONDS = 59
MAX_MINUTES = 59
MAX_HOURS = 23

MILLISECONDS_PER_MINUTE = MILLISECONDS_PER_SECOND * SECONDS_PER_MINUTE
MILLISECONDS_PER_HOUR = MILLISECONDS_PER_MINUTE * MINUTES_PER_HOUR
MILLISECONDS_PER_DAY = MILLISECONDS_PER_HOUR * HOURS_PER_DAY

SECONDS_PER_HOUR = SECONDS_PER_MINUTE * MINUTES_PER_HOUR
SECONDS_PER_DAY = SECONDS_PER_HOUR * HOURS_PER_DAY

MINUTES_PER_DAY = MINUTES_PER_HOUR * HOURS_PER_DAY
```

# Constructors
```c_cpp
Time(); // default to 0:0:0:0

Time(hour_type hours,                // 0..23
     minute_type minutes,            // 0..59
     second_type seconds,            // 0..59
     millisecond_type milliseconds); // 0..999

Time(Time const& time); // Copy time from source time.
```

# Operators
```c_cpp
Time& operator =(Time const& time);
bool operator <(Time const& other) const;
bool operator <=(Time const& other) const;
bool operator >(Time const& other) const;
bool operator >=(Time const& other) const;
bool operator ==(Time const& other) const;
bool operator !=(Time const& other) const;
Time& operator +=(uint32_t milliseconds);
Time& operator -=(uint32_t milliseconds);
Time operator +(size_type milliseconds) const;
Time operator -(size_type milliseconds) const;
diff_type operator -(Time const& other) const;
Time operator ++(); // Prefix - add a millisecond.
Time operator ++(int); // Postfix - add a millisecond.
Time operator --(); // Prefix - subtract a millisecond.
Time operator --(int); // Postfix - subtract a millisecond.
```
