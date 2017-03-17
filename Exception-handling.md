## Exception handling in tw00ny

In tw00ny we use a wrapper decorator on all views:


`
@wrapper(view='templates/index.html')
def index(context, request):
    return dict(request=request)
`

Normally you would use a config_view decorator.

