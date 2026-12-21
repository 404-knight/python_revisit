### Decorators and Metadata

- One of the problems with decorators is that they obscure the decorated function's metadata.

### functools.wraps()
- The wraps() function from the functools module is a decorator that you use when defining a decorator. If you use it to decorate the wrapper function that you decorate the wrapper function that your decorator returns, it will modify wrapper's metadata to look like the funtion you are decorating.
- Notice that wraps() decorator takes the function you are decorating as an argument.
