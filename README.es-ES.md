

# Configuración independiente por columnas (con Kirby Blocks)

Con el sistema de diseños y bloques actual, no es posible obtener configuraciones independientes por columna y mantener un flujo de trabajo adecuado en el panel. La primera idea fue anidar diseños dentro de diseños, pero esto no resultó realmente práctico.

La idea actual es contar con un diseño que pueda abarcar múltiples filas y represente un contenedor de sección. Dentro de estas filas se encuentran bloques de columna que tienen configuraciones independientes y otro bloque interno que representa el contenido de la columna.


## Organización del diseño:
- Sección (type: layout)
  - tiene configuraciones propias del diseño
  - representa filas / sección
- Fila (representada por secciones)
  - es posible obtener configuraciones independientes por fila agregando múltiples secciones
```yaml
name: Rows
type: layout
layouts:
  - "1/1"
  - "1/2, 1/2"
  - "1/4, 1/4, 1/4, 1/4"
  - "1/3, 2/3"
  - "2/3, 1/3"
  - "1/3, 1/3, 1/3"
  - "1/1, 1/2, 1/2"
settings:
  fields:
    class:
      type: text
      width: 1/2
    id:
      type: text
      width: 1/2
    image:
      label: Background image
      type: files
fieldsets:
  column:
    extends: blocks/column
```
- Columna (type: blocks)
  - contenido interno (type: blocks)
    - es un bloque anidado que se renderiza posteriormente
  - es posible obtener configuraciones independientes con una pestaña personalizada
```yaml
name: Column
preview: fields # required for nested blocks preview (Kirby-Fields-Block Plugin)
wysiwyg: true # required for nested blocks preview (Kirby-Fields-Block Plugin)
label: false
max: 1
tabs:
  content:
    fields:
      text:
        label: Content
        type: blocks
        fieldsets:
          - text
          - heading
  styles:
    fields:
      class:
        type: text
        width: 1/3
      settingsId:
        type: text
        width: 1/3
      style:
        type: text
        width: 1/3
      image:
        label: Background image
        type: files
```
![image info](./screenshot_1.png)
![image info](./screenshot_2.png)


## Características

- vista previa completa en el panel
- configuraciones independientes para filas / columnas

## Problemas
- un poco engorroso al usar múltiples bloques en una sola columna

## Renderizado del contenido
Plantilla para column.yml:
```html
<div class="<?= $block->class()?>" style="<?= $block->style() ?>" id="<?= $block->settingsId() ?>">
  <?= $block->content()->text()->toBlocks() ?>
</div>
```
