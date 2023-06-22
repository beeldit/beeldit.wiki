# ¿Para que sirve el hive de core?

# Relaciones

## Añadir campo relación en un formulario
- En el config del modelo, en los fillables debe estar añadido este campo relacion

- Añadir el campo en el formulario. Debe ser tipo integer

- En el formulario, en el objeto uiSchema, tendríamos que definir el widget a utilizar en ese campos

```
tenant_id: {
    "ui:widget": "tenant-selector"
}
```

- En el formulario, en el objeto customWidget añadir el widget que vamos a usar

## Añadir campo relación en un listado
- En el modelo de laravel debe estar la función relación

- En el config del modelo, en los relations, debe estar configurada la relacion añadiendo el nombre de la función relación del modelo

- En services/useIndex añadir en el filter path la relación para que nos la traiga. Por ejemplo ?relations=tenant

- En tableConfig añadir la nueva columna.
```
{
  name: 'tenant',
  label: 'tenant',
  key: 'tenant.name',
  type: 'string',
  show: true,
  allowOrder: true,
}
``` 

## Añadir un filtro en un listado
- En el config del modelo, en los filter_by debe estar este campo configurado. La configuración debe ser del siguiente modo

`['field' => {campo_relacionado}]`

- En filter config añadir en el formulario el campo de relación. Tiene que ser de tipo integer

- En filterUIConfig añadir el widget para el campo de la ralación

```
tenant_id: {
    "ui:widget": "tenant-selector"
}
```



# Añadir una acción con confirmación a un listado

# Añadir una acción con formulario