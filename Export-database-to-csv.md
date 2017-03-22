## Export database to csv
Use below code to export any database to a csv-file:

```
from pyramid.response import FileResponse
from gluon import DAL, Field

.......

# create/connect database and table
db=DAL('sqlite://storage.sqlite')
db.define_table('person',
                Field('id', 'id'), \
                Field('name', 'string', requires=IS_NOT_EMPTY()))

.......

def exportedcsv(context, request):
    rows = db(db.person).select()
    strExport = ''
    intColCount = 0
    # get columnnames
    for colname in rows.colnames:
        strExport += str(colname) + ';'
        intColCount += 1
    strExport += '\n'
    # get fields in rows
    for row in rows:
        for intCol in range(0, intColCount):
            strExport += str(row[rows.colnames[intCol]]) + ';'
        strExport += '\n'
    f = open('export.csv', 'w')
    f.write(strExport)
    f.close()
    response = FileResponse(
    'export.csv',
    request=request,
    content_type='text/csv')
    return response

.......

if __name__ == '__main__':
    config = Configurator()
    config.add_route('exportedcsv', '/exported.csv')
    config.add_view(exportedcsv, route_name='exportedcsv')
    
```

Don't forget to include the standard dependencies and start the server as usual.

Have fun ;)