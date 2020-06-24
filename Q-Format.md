# Introduction
[Q-Format](https://en.wikipedia.org/wiki/Q_(number_format)) is a binary, fixed-point number format. Tinymind contains a template library which allows us to specify the number of integer as well as the number of fractional bits as template parameters. Q-Format can be used in lieu of floating point numbers when fixed-point precision is adequate (or when we don't have an FPU at all!).
# Tinymind QValue Class Diagram
QValue uses several classes within qformat.hpp to accomplish its goals. The relationship between the classes is presented here.
![QValue Class Diagram](https://github.com/intel/cppnnml/blob/master/uml/qformat/qformat_class.png)
# Tinymind QValue
Tinymind contains a C++ template library for defining and using Q format values. The template class is called QValue. The template declaration is here:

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
# Compile-Time Type Selection
QValue uses compile-time type selection to choose the minimally-sized types for: Fixed part, fractional part, as well as the whole value representation (fixed + fractional).

`template<unsigned NumFixedBits, unsigned NumFractionalBits, bool QValueIsSigned, template<typename, unsigned> class QValueRoundingPolicy = 
TruncatePolicy>`

`struct QValue`

`{`

    ...

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::FullWidthValueType                     FullWidthValueType;`

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::FixedPartFieldType                     FixedPartFieldType;`

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::FractionalPartFieldType                FractionalPartFieldType;`

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::FullWidthFieldType                     FullWidthFieldType;`

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::MultiplicationResultFullWidthFieldType MultiplicationResultFullWidthFieldType;`

    `typedef typename QTypeChooser<NumberOfFixedBits, NumberOfFractionalBits, IsSigned>::DivisionResultFullWidthFieldType       DivisionResultFullWidthFieldType;`

As you can see from the code snippet above, it does this via a template class whose purpose is to choose the optimal types, `QTypeChooser`.

`template<unsigned NumFixedBits, unsigned NumFractionalBits, bool IsSigned>`

`struct QTypeChooser`

`{`

    `typedef typename FullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::FixedPartFieldType                                         FixedPartFieldType;`

    `typedef typename FullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::FractionalPartFieldType                                    FractionalPartFieldType;`

    `typedef typename FullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::FullWidthFieldType                                         FullWidthFieldType;`

    `typedef typename FullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::FullWidthValueType                                         FullWidthValueType;`

    `typedef typename MultiplicationResultFullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::MultiplicationResultFullWidthFieldType MultiplicationResultFullWidthFieldType;`

    `typedef typename DivisionResultFullWidthFieldTypeChooser<NumFixedBits + NumFractionalBits, IsSigned>::DivisionResultFullWidthFieldType             DivisionResultFullWidthFieldType;`

`};`

`QTypeChooser` adds the number of fixed bits and number of fractional bits and passes that value, along with the signed flag, to `FullWidthFieldTypeChooser`. At bottom, everyone uses the class `FullWidthFieldTypeChooser` for selecting types. FullWidthFieldTypeChooser analyzes the template parameters for number of fixed bits + number of fractional bits as well as the sign bit at compile time and make the type selection.

`template<unsigned NumBits, bool IsSigned>`

`struct FullWidthType`

`{};`

`template<>`

`struct FullWidthType<8, false>`

`{`

    `typedef uint8_t FractionalPartFieldType;`

    `typedef uint8_t FixedPartFieldType;`

    `typedef uint8_t FullWidthFieldType;`

    `typedef uint8_t FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<8, true>`

`{`

    `typedef uint8_t FractionalPartFieldType;`

    `typedef int8_t  FixedPartFieldType;`

    `typedef uint8_t FullWidthFieldType;`

    `typedef int8_t  FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<16, false>`

`{`

    `typedef uint16_t FractionalPartFieldType;`

    `typedef uint16_t FixedPartFieldType;`

    `typedef uint16_t FullWidthFieldType;`

    `typedef uint16_t FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<16, true>`

`{`

    `typedef uint16_t FractionalPartFieldType;`

    `typedef int16_t  FixedPartFieldType;`

    `typedef uint16_t FullWidthFieldType;`

    `typedef int16_t  FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<32, false>`

`{`

    `typedef uint32_t FractionalPartFieldType;`

    `typedef uint32_t FixedPartFieldType;`

    `typedef uint32_t FullWidthFieldType;`

    `typedef uint32_t FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<32, true>`

`{`

    `typedef uint32_t FractionalPartFieldType;`

    `typedef int32_t  FixedPartFieldType;`

    `typedef uint32_t FullWidthFieldType;`

    `typedef int32_t  FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<64, false>`

`{`

    `typedef uint64_t FractionalPartFieldType;`

    `typedef uint64_t FixedPartFieldType;`


    `typedef uint64_t FullWidthFieldType;`

    `typedef uint64_t FullWidthValueType;`

`};`

`template<>`

`struct FullWidthType<64, true>`

`{`

    `typedef uint64_t FractionalPartFieldType;`

    `typedef int64_t  FixedPartFieldType;`

    `typedef uint64_t FullWidthFieldType;`

    `typedef int64_t  FullWidthValueType;`

`};`

`template<unsigned NumBits, bool IsSigned>`

`struct FullWidthFieldTypeChooser`

`{`

    `static_assert(NumBits <= 64, "NumBits must be <= 64.");`

    `static const unsigned Result = (NumBits <= 8) ? 8 : (NumBits <= 16) ? 16 : (NumBits <= 32) ? 32 : 64;`

    `typedef typename FullWidthType<Result, IsSigned>::FractionalPartFieldType FractionalPartFieldType;`

    `typedef typename FullWidthType<Result, IsSigned>::FixedPartFieldType      FixedPartFieldType;`

    `typedef typename FullWidthType<Result, IsSigned>::FullWidthFieldType      FullWidthFieldType;`

    `typedef typename FullWidthType<Result, IsSigned>::FullWidthValueType      FullWidthValueType;`

`};`

The representation of the Q-Format value is stored within QValue as a union.

`union`

`{`

    `struct`

    `{`

        `FractionalPartFieldType mFractionalPart : NumberOfFractionalBits;`

        `FixedPartFieldType mFixedPart : NumberOfFixedBits;`

    `};`

    `FullWidthFieldType mValue;`

`};`

This allows us to operate upon Q-Format values as if they were regular integers. Most of the code within [qformat.hpp](https://github.com/intel/cppnnml/blob/master/cpp/qformat.hpp) is providing the operator overloads necessary to treat QValues as if they were regular integers.

Let's look at an example. From the unit test ([qformat_unit_test.cpp](https://github.com/intel/cppnnml/blob/master/unit_test/qformat/qformat_unit_test.cpp)):

`typedef tinymind::QValue<8, 8, false, tinymind::RoundUpPolicy> UnsignedQ8_8Type;`

This defines a Q-Format type which uses 8 bits to represent the fixed portion as well as 8 bits to represent the fractional portion of the Q-Format value. We have chosen unsigned via the template parameter `false`. The rounding policy is overridden from the default of `TruncatePolicy` to `RoundUpPolicy`. By inspecting the QTypeChooser code you can see that we will choose a uint16_t for both fixed part as well as fractional part of the Q-Format value. Because we are using 8 bits for the fractional part, there are 256 unique values between 0 and 1. Our resolution is calculated to be 2^-8 or 0.00390625. To represent the value 1.5 in this format, we would write it as 0x180. This is the value 1 left-shifted by the number of fractional bits + 1/2 of the range provided by the fractional bits (i.e. 2^8 >> 1 or 2^7, which is 0x80).
# Using QValues
From the unit test ([qformat_unit_test.cpp](https://github.com/intel/cppnnml/blob/master/unit_test/qformat/qformat_unit_test.cpp)) we can study how QValues are used. Since we should be supporting all common mathematical operators, we can treat them as if they are normal PODs (plain-old data).

## Addition

`BOOST_AUTO_TEST_CASE(test_case_addition)`

`{`

    `UnsignedQ8_8Type uQ0(0, 0);`

    `UnsignedQ8_8Type uQ1(0, 1);`

    `UnsignedQ8_8Type uQ2(1, 1);`

    `UnsignedQ8_8Type uQ3;`

`...`

    `uQ0 += 0;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0) == uQ0.getValue());`

    `uQ0 += uQ0;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0) == uQ0.getValue());`

    `uQ0 += uQ1;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(1) == uQ0.getValue());`

    `uQ0 += 1;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(2) == uQ0.getValue());`

    `uQ0 += uQ2;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x103) == uQ0.getValue());`

    `uQ3 = uQ1 + uQ2;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x102) == uQ3.getValue());`

`...`

We can add both other QValues of the same type as well as integers which have the same underlying representation of the full value. Subtraction is similar.

## Subtraction

`BOOST_AUTO_TEST_CASE(test_case_subtraction)`

`{`

    `UnsignedQ8_8Type uQ0(1, 1);`

    `UnsignedQ8_8Type uQ1(0, 1);`

    `UnsignedQ8_8Type uQ2(0, 0xFF);`

    `UnsignedQ8_8Type uQ3;`

    `SignedQ8_8Type Q0(1, 0);`

    `SignedQ8_8Type Q1(-1, 0);`

    `SignedQ8_8Type Q2(1, 0);`

    `SignedQ8_8Type Q3;`

`...`

    `uQ3 = uQ0 - uQ1;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x100) == uQ3.getValue());`

    `uQ3 = uQ3 - uQ2;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x1) == uQ3.getValue());`

    `uQ0 -= 0;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x101) == uQ0.getValue());`

    `uQ0 -= uQ1;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0x100) == uQ0.getValue());`

    `uQ0 -= 1;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0xFF) == uQ0.getValue());`

    `uQ0 -= uQ2;`
    `BOOST_TEST(static_cast<UnsignedQ8_8Type::FullWidthValueType>(0) == uQ0.getValue());`

    `Q0 -= 0;`
    `BOOST_TEST(static_cast<SignedQ8_8Type::FullWidthValueType>(0x100) == Q0.getValue());`

    `Q0 -= Q1;`
    `BOOST_TEST(static_cast<SignedQ8_8Type::FullWidthValueType>(0x200) == Q0.getValue());`

    `Q0 -= Q2;`
    `BOOST_TEST(static_cast<SignedQ8_8Type::FullWidthValueType>(0x100) == Q0.getValue());`

    `Q0 -= Q2;`
    `BOOST_TEST(static_cast<SignedQ8_8Type::FullWidthValueType>(0x0) == Q0.getValue());`

    `Q0 -= Q2;`
    `BOOST_TEST(static_cast<SignedQ8_8Type::FullWidthValueType>(0xFF00) == Q0.getValue());`

Here I am showing both signed as well as unsigned Q-Format types.

