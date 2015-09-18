# Adding Dynamic Finder to Query given object's history

1. Add "import org.codehaus.groovy.grails.plugins.orm.auditable.AuditLogEvent" to the domain class.
2. Add the following code to the domain class to specify the getChanges method: 

```groovy
List getChanges() { 
  AuditLogEvent.findAllByClassNameAndPersistedObjectId(
                    this.getClass().getName(), this.id) 
}
```

3. Add to your Controller:
```groovy
def show = { 
  def domainInst = YourDomain.get(params.id) 
  def domainChanges = domainInst.getChanges() 
  return [domainInst: domainInst, domainChanges:domainChanges] 
}
```

4. Add apropriate views for the new Controller class to query the audit log for the changes and to list them.