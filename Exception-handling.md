## Exception handling in tw00ny

In tw00ny we use a wrapper decorator on all views:


`
@wrapper(view='templates/index.html')
`

But you can stack the regular decorator on top of the tw00ny wrapper decorator:

```
import logging
logging.basicConfig(filename='oeecockpit.log', level=logging.DEBUG)

...

@view_config(context=Exception)
@wrapper(view='templates/exception.html',dbs=[dbmain, dbSinbad])
def exception_view(context, request):
    strDateTime = str(datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
    logging.error(strDateTime + " : %s" % context + ' - ' + str(request.client_addr), exc_info=(context))
    return dict(request=request, \
                context=context)   

if __name__=='__main__':
    ...
    config.add_view(exception_view, context=Exception)
```


Normally you would use a config_view decorator.

