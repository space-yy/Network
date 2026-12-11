# IPv6 Addressing

## Hexadecimal Number System

- A base-16 number system
- Uses **numbers 0 - 9** and **letters A–F**
- **0 1 2 3 4 5 6 7 8 9 A B C D E F**
- An IPv6 address groups hexadecimal digits into **hextets** of four digits, making the long address easier to read

## IPv6 Addressing Formats

- IPv6 addresses are written using hexadecimal digits
- 128 bits long
- Each hexadecimal digit represents 4 bits, giving a total of 32 digits
- Not case sensitive
- Can be written in uppercase and lowercase

Example: `2001:0DC8:E004:0001:0000:0000:0000:F00A`

- 8 groups of 16 bits = 128 bits in total.

## Preferred Format

- Preferred format for writing an IPv6 address is **x : x : x : x : x : x : x : x**, with each **x** consisting of four hexadecimal values
- In IPv6, a hextet is the unofficial term used to refer to a segment of 16 bits, or four hexadecimal values
- Each **x** is a single hextet which is 16 bits or four hexadecimal digits
- The preferred format writes out all 32 hexadecimal digits
- It does not necessarily mean that it is the ideal method for representing the IPv6 address

Examples of IPv6 addresses written in full:

- `2001:0db8:0000:1111:0000:0000:0000:0200`
- `2001:0db8:0000:00a3:abcd:0000:0000:1234`
- `2001:0db8:000a:0001:ce12:9aff:fe9a:19ac`
- `2001:0db8:aaaa:0001:0000:0000:0000:0000`
- `fe80:0000:0000:0000:0123:4567:89ab:cdef`
- `fe80:0000:0000:0000:0000:0000:0000:0001`
- `fe80:0000:0000:0000:ce12:9aff:fe9a:19ac`
- `0000:0000:0000:0000:0000:0000:0000:0001`

## IPv6 Formatting Rules

### Rule 1 - Omit Leading 0's

- Leading zeros in each hextet can be removed. Keep at least one zero if the whole hextet is zero.
- Only remove zeros at the beginning, not at the end of a hextet.

Examples:
- `2001:0db8:acad:a088:0000:0000:7000:0123` → `2001:db8:acad:a088:0:0:7000:123`
- `2001:0db8:0a00:000a:00dd:c000:e000:0001` → `2001:db8:a00:a:dd:c000:e000:1`

### Rule 2 - The Double Colon ::

- A continuous group of all-zero hextets can be replaced with `::`.
- Only use `::` once in an IPv6 address so the number of omitted hextets can be worked out.

Examples:
- `2001:0db8:acad:a088:0000:0000:7000:0123` → `2001:db8:acad:a088::7000:123`
- `2001:0db8:acad:000a:0000:0000:0000:0001` → `2001:db8:acad:a::1`

### What if there are two separate groups of zeros?

- If there are two separate groups of zero hextets, use `::` on the longest group.
- Example: `2001:db8:0000:0000:0000:1234:0000:5678` → `2001:db8::1234:0:5678`.
