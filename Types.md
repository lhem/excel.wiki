# Types

Numbers, text, boolean and error values are supported as cell values and formulas accept Arrays, References, Blank and Missing values. One type may be converted to another type automatically according to context and functions may accept any combination of these values. Blanks and missing arguments may be converted to empty strings, zero, false and also any of the exceptional numeric values. *Sum types* that combine these data types are supported which also allow references to user defined functions.

Range references may refer to a single cell or a rectangular range. Some arguments allow for full range references to columns, rows or sheets and to non-contiguous and 3D ranges. External references to closed workbooks are treated like values or arrays in formulas.

Arrays may refer to a single element, a one dimensional row or column vector or a matrix with up to 2^20 rows or columns. An array is specified by a delimited list of values enclosed in curly brackets containing any type of values although may not contain formatted numbers or formulas. Array constants can be inserted anywhere in a formula in place of a value. Data types in arrays are not converted by default in input arguments.



