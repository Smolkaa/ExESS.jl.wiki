### Notes

* The usage of `BigFloat` types in the grid generation is generally discouraged as it can lead to wrong range checks and unexpected behaviour of the `coord2idx` function. Generally, a floating type of `Float32` is sufficient for all global discretizations.