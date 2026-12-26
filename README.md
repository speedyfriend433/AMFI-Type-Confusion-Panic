# Merry Christmas! Here's AMDI panic gift

AMFI's in-kernel launch-constraint engine (TLE) evaluates Lightweight Code Requirements (LWCRs). An LWCR can contain an
`entitlements: { $query: [ [opcode, param], ... ] }` clause. `TLE::queryOpDeserializer` only checks that each `$query`
element is a sequence of 2 elements. At evaluation time, the `TLE::QueryOperation::Execute` block calls
`der_vm_integer_from_context()` on element[0] (the opcode) without a type check. If the attacker puts a UTF8String (or a
dictionary, etc.) there, `der_decode_number` fails, CoreEntitlements calls `CERuntime->abort`, and AMFI's
`amfiPanic()` does `panic("CoreEntitlments has triggered a panic")`.

## Unpatched. still reproduces on latest iOS / macOS 27.4b1
