# Introduction
[Q-Format](https://en.wikipedia.org/wiki/Q_(number_format)) is a binary, fixed-point number format. Tinymind contains a template library which allows us to specify the number of integer as well as the number of fractional bits as template parameters. Q-Format can be used in lieu of floating point numbers when fixed-point precision is adequate (or when we don't have an FPU at all!).
# Tinymind QValue
Tinymind contains a C++ template library for defining and using Q format value. The template class is called QValue. The template declaration is here:

`template<`

`unsigned NumFixedBits,`

`unsigned NumFractionalBits,`

`bool QValueIsSigned,`

`template<typename, unsigned> class QValueRoundingPolicy = TruncatePolicy>`

`struct QValue`
`{`
`...`

**NumFixedBits** - Number of bits for the integer portion of the fixed-point value.

**NumFractionalBits** - Number of bits for the fractional portion of the fixed-point value.

**QValueIsSigned** - true - 1 bit reserved in the integer portion for the sign bit, false - no sign bit

**QValueRoundingPolicy** - A [template template parameter](https://riptutorial.com/cplusplus/example/10838/template-template-parameters) which specifies a policy class to handle rounding. Tinymind provides 2 options but you can define your own as well. One option which tinymind provides is TruncatePolicy. This rounds the Q format value by dropping the lower bits (e.g. integer division does this). The other option which tinymind provides is RoundUpPolicy. RoundUpPolicy rounds up to the nearest fractional value.