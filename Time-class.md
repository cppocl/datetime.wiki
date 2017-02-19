# Types
```c++
typedef uint32_t size_type;
typedef int32_t diff_type;
typedef uint16_t millisecond_type;
typedef uint8_t second_type;
typedef uint8_t minute_type;
typedef uint8_t hour_type;
```

# Constants
```c++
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
```c++
Time() throw(); // default to 0:0:0:0

Time(hour_type hours,                // 0..23
     minute_type minutes,            // 0..59
     second_type seconds,            // 0..59
     millisecond_type milliseconds) throw(); // 0..999

Time(Time const& time) throw(); // Copy time from source time.
```

# Operators
```c++
Time& operator =(Time const& time) throw();
bool operator <(Time const& other) const throw();
bool operator <=(Time const& other) const throw();
bool operator >(Time const& other) const throw();
bool operator >=(Time const& other) const throw();
bool operator ==(Time const& other) const throw();
bool operator !=(Time const& other) const throw();
Time& operator +=(uint32_t milliseconds) throw();
Time& operator -=(uint32_t milliseconds) throw();
Time operator +(size_type milliseconds) const throw();
Time operator -(size_type milliseconds) const throw();
diff_type operator -(Time const& other) const throw();
Time operator ++() throw(); // Prefix - add a millisecond.
Time operator ++(int) throw(); // Postfix - add a millisecond.
Time operator --() throw(); // Prefix - subtract a millisecond.
Time operator --(int) throw(); // Postfix - subtract a millisecond.
```

# Static member functions
```c++
static void SplitMilliseconds(size_type& hours,
                              size_type& minutes,
                              size_type& seconds,
                              size_type& milliseconds) throw();

static size_type ToMilliseconds(size_type hours,
                                size_type minutes,
                                size_type seconds,
                                size_type milliseconds) throw();
```
