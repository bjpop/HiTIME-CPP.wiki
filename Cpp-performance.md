Notes about Cpp performance:

- consider using std::vector::reserve when allocating new vectors, where we already know the size in advance.
- if we know the size of the array in advance then std::array<T, N> might be even better than vector.
- try to avoid building new arrays/vectors when it is possible to overwrite the data in an existing array/vector.
- try to decompose larger functions/methods into smaller ones, so that we do not retain data in scope for unnecessarily long periods.


