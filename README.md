# Alert Coalescer

Fold adjacent alerts into incidents when their service and rule match and the gap in seconds stays within the cooldown. Output includes start, end and count.

Use synthetic or approved local data. Keep real logs, identifiers and credentials out of version control. This is a focused review aid, and its results require human verification.

## Run locally

Use Python 3.11 or newer. All dependencies are in the standard library.

~~~sh
python main.py
python main.py example.json
python test_main.py
~~~

Copy the sample to a file outside this repository to try your own values. Pass its path to the program or use `python main.py -` to read JSON from standard input. The program writes its result to standard output. It makes no network calls.

## Example input

~~~json
{
  "cooldown": 10,
  "alerts": [
    [
      21,
      "api",
      "disk"
    ],
    [
      5,
      "api",
      "disk"
    ],
    [
      12,
      "api",
      "disk"
    ],
    [
      35,
      "api",
      "disk"
    ]
  ]
}
~~~

## Expected output

~~~json
[
  [
    "api",
    "disk",
    5,
    21,
    3
  ],
  [
    "api",
    "disk",
    35,
    35,
    1
  ]
]
~~~

## Second case

For this input

~~~json
{
  "cooldown": 1,
  "alerts": [
    [
      1,
      "a",
      "x"
    ],
    [
      1,
      "a",
      "y"
    ]
  ]
}
~~~

the result is

~~~json
[
  [
    "a",
    "x",
    1,
    1,
    1
  ],
  [
    "a",
    "y",
    1,
    1,
    1
  ]
]
~~~

## Reuse

Import `analyze` from `main.py` to call the same logic on a decoded JSON value. Match the field names, types and units in the examples. The tests check both cases above. The examples use illustrative data.
