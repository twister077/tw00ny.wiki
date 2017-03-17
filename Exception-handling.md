## Exception handling in tw00ny

In this wiki you see how easy it is to use the regular Pyramid decorator on top of the wrapper decorator of tw00ny.

In tw00ny we use a wrapper decorator on all views:

`
@wrapper(view='templates/index.html')
`

This wrapper decorator enables us to use the web2py templating language. Normally you would use a config_view decorator. But you can stack the regular decorator on top of the tw00ny wrapper decorator:

```
import logging

...

logging.basicConfig(filename='pyramid.log', level=logging.DEBUG)

...

@view_config(context=Exception)
@wrapper(view='templates/exception.html')
def exception_view(context, request):
    strDateTime = str(datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
    logging.error(strDateTime + " : %s" % context + ' - ' + str(request.client_addr), exc_info=(context))
    return dict(request=request, \
                context=context)   

if __name__=='__main__':
    ...
    config.add_view(exception_view, context=Exception)
```

You can stack different decorators on top of the wrapper decorator of tw00ny.
