Arbol del Modulo:



\# Módulo Odoo: \*\*inventory\\\_transfer\\\_request\*\* — Sistema de control de solicitud de transferencias entre bodegas



Este módulo permite que usuarios creen \*\*solicitudes de transferencia de inventario\*\* entre varias bodegas y que responsables las \*\*aprueben/rechacen\*\*. Al aprobar, el sistema \*\*genera automáticamente un Picking interno\*\* en Odoo (stock.picking) con sus movimientos (stock.move). Está pensado para Odoo 16 (Community/Enterprise).



> Si usas Odoo 17, el módulo funciona con mínimas variaciones (nombres de vistas y pequeños ajustes).



---



**## Árbol del módulo**



inventory\_transfer\_request/

├── \_\_init\_\_.py

├── \_\_manifest\_\_.py

├── README.md

├── security/

│   ├── ir.model.access.csv

│   └── security.xml

├── data/

│   ├── sequence.xml

│   └── mail\_template.xml

├── models/

│   ├── \_\_init\_\_.py

│   └── transfer\_request.py

├── views/

│   ├── transfer\_request\_views.xml

│   └── menus.xml

└── static/

&nbsp;   └── description/

&nbsp;       └── icon.png (opcional)





**## \_\_manifest\_\_.py**



python

\# -\*- coding: utf-8 -\*-

{

&nbsp;   "name": "Inventory Transfer Request",

&nbsp;   "summary": "Solicitudes y aprobaciones de transferencias entre bodegas, con creación automática de pickings internos",

&nbsp;   "version": "16.0.1.0.0",

&nbsp;   "category": "Inventory/Operations",

&nbsp;   "author": "Tu Organización",

&nbsp;   "license": "LGPL-3",

&nbsp;   "depends": \[

&nbsp;       "base",

&nbsp;       "mail",

&nbsp;       "stock",

&nbsp;   ],

&nbsp;   "data": \[

&nbsp;       "security/security.xml",

&nbsp;       "security/ir.model.access.csv",

&nbsp;       "data/sequence.xml",

&nbsp;       "data/mail\_template.xml",

&nbsp;       "views/transfer\_request\_views.xml",

&nbsp;       "views/menus.xml",

&nbsp;   ],

&nbsp;   "application": True,

}





**## \_\_init\_\_.py**





\# -\*- coding: utf-8 -\*-

from . import models

```



---



\## `models/\_\_init\_\_.py`



```python

\# -\*- coding: utf-8 -\*-

from . import transfer\_request

```



---



**## models/transfer\_request.py**





\# -\*- coding: utf-8 -\*-

from odoo import api, fields, models, \_, exceptions

from odoo.exceptions import UserError, ValidationError





class TransferRequest(models.Model):

&nbsp;   \_name = "transfer.request"

&nbsp;   \_description = "Solicitud de Transferencia entre Bodegas"

&nbsp;   \_inherit = \["mail.thread", "mail.activity.mixin"]

&nbsp;   \_order = "id desc"



&nbsp;   name = fields.Char(string="Referencia", default="New", copy=False, required=True, tracking=True)

&nbsp;   requested\_by\_id = fields.Many2one("res.users", string="Solicitante", default=lambda self: self.env.user, tracking=True)

&nbsp;   company\_id = fields.Many2one("res.company", string="Compañía", default=lambda self: self.env.company, required=True)



&nbsp;   source\_warehouse\_id = fields.Many2one("stock.warehouse", string="Bodega Origen", required=True, tracking=True)

&nbsp;   dest\_warehouse\_id = fields.Many2one("stock.warehouse", string="Bodega Destino", required=True, tracking=True)



&nbsp;   scheduled\_date = fields.Datetime(string="Fecha Programada", tracking=True)

&nbsp;   priority = fields.Selection(\[

&nbsp;       ("0", "Normal"),

&nbsp;       ("1", "Alta"),

&nbsp;       ("2", "Urgente"),

&nbsp;   ], string="Prioridad", default="0", tracking=True)



&nbsp;   line\_ids = fields.One2many("transfer.request.line", "request\_id", string="Líneas")



&nbsp;   state = fields.Selection(\[

&nbsp;       ("draft", "Borrador"),

&nbsp;       ("submitted", "En revisión"),

&nbsp;       ("approved", "Aprobada"),

&nbsp;       ("rejected", "Rechazada"),

&nbsp;       ("done", "Completada"),

&nbsp;       ("cancel", "Cancelada"),

&nbsp;   ], string="Estado", default="draft", tracking=True)



&nbsp;   note = fields.Text("Notas")



&nbsp;   picking\_id = fields.Many2one("stock.picking", string="Picking", readonly=True, copy=False, tracking=True)

&nbsp;   picking\_state = fields.Selection(related="picking\_id.state", string="Estado Picking", store=False)



&nbsp;   total\_qty = fields.Float(string="Total Cantidad", compute="\_compute\_total\_qty", store=True)



&nbsp;   @api.depends("line\_ids.quantity")

&nbsp;   def \_compute\_total\_qty(self):

&nbsp;       for rec in self:

&nbsp;           rec.total\_qty = sum(rec.line\_ids.mapped("quantity"))



&nbsp;   @api.constrains("source\_warehouse\_id", "dest\_warehouse\_id")

&nbsp;   def \_check\_warehouses(self):

&nbsp;       for rec in self:

&nbsp;           if rec.source\_warehouse\_id and rec.dest\_warehouse\_id and rec.source\_warehouse\_id == rec.dest\_warehouse\_id:

&nbsp;               raise ValidationError(\_("La bodega origen y destino no pueden ser la misma."))



&nbsp;   def action\_submit(self):

&nbsp;       for rec in self:

&nbsp;           if not rec.line\_ids:

&nbsp;               raise UserError(\_("Agregue al menos una línea para enviar la solicitud."))

&nbsp;           if rec.name == "New":

&nbsp;               rec.name = self.env\["ir.sequence"].next\_by\_code("transfer.request") or \_("New")

&nbsp;           rec.state = "submitted"



&nbsp;   def action\_approve(self):

&nbsp;       self.\_check\_manager\_rights()

&nbsp;       for rec in self:

&nbsp;           if rec.state not in ("submitted", "draft"):

&nbsp;               raise UserError(\_("Solo solicitudes en borrador o en revisión pueden aprobarse."))

&nbsp;           picking = rec.\_create\_internal\_picking()

&nbsp;           rec.write({

&nbsp;               "state": "approved",

&nbsp;               "picking\_id": picking.id,

&nbsp;           })

&nbsp;           # opcional: enviar correo

&nbsp;           template = self.env.ref("inventory\_transfer\_request.mail\_template\_transfer\_request\_approved", False)

&nbsp;           if template:

&nbsp;               template.send\_mail(rec.id, force\_send=True)

&nbsp;       return True



&nbsp;   def action\_reject(self):

&nbsp;       self.\_check\_manager\_rights()

&nbsp;       self.write({"state": "rejected"})



&nbsp;   def action\_cancel(self):

&nbsp;       for rec in self:

&nbsp;           if rec.picking\_id and rec.picking\_id.state not in ("cancel", "done"):

&nbsp;               rec.picking\_id.action\_cancel()

&nbsp;       self.write({"state": "cancel"})



&nbsp;   def action\_mark\_done(self):

&nbsp;       for rec in self:

&nbsp;           if rec.picking\_id and rec.picking\_id.state == "done":

&nbsp;               rec.state = "done"

&nbsp;           else:

&nbsp;               raise UserError(\_("El picking asociado no está en 'Hecho'. Valide primero el picking."))



&nbsp;   def \_check\_manager\_rights(self):

&nbsp;       if not self.env.user.has\_group("inventory\_transfer\_request.group\_transfer\_request\_manager"):

&nbsp;           raise UserError(\_("Solo los responsables pueden realizar esta acción."))



&nbsp;   def \_create\_internal\_picking(self):

&nbsp;       self.ensure\_one()

&nbsp;       wh\_src = self.source\_warehouse\_id

&nbsp;       wh\_dst = self.dest\_warehouse\_id

&nbsp;       if not wh\_src.int\_type\_id:

&nbsp;           raise UserError(\_("La bodega origen no tiene un tipo de operación interna configurado."))



&nbsp;       picking\_vals = {

&nbsp;           "picking\_type\_id": wh\_src.int\_type\_id.id,

&nbsp;           "location\_id": wh\_src.lot\_stock\_id.id,

&nbsp;           "location\_dest\_id": wh\_dst.lot\_stock\_id.id,

&nbsp;           "scheduled\_date": self.scheduled\_date,

&nbsp;           "origin": self.name,

&nbsp;           "company\_id": self.company\_id.id,

&nbsp;           "priority": self.priority,

&nbsp;       }

&nbsp;       picking = self.env\["stock.picking"].create(picking\_vals)



&nbsp;       move\_vals\_list = \[]

&nbsp;       for line in self.line\_ids:

&nbsp;           if line.quantity <= 0:

&nbsp;               raise UserError(\_("La cantidad debe ser mayor que cero para %s") % (line.product\_id.display\_name,))

&nbsp;           move\_vals\_list.append({

&nbsp;               "name": line.description or line.product\_id.display\_name,

&nbsp;               "product\_id": line.product\_id.id,

&nbsp;               "product\_uom": line.uom\_id.id,

&nbsp;               "product\_uom\_qty": line.quantity,

&nbsp;               "picking\_id": picking.id,

&nbsp;               "location\_id": wh\_src.lot\_stock\_id.id,

&nbsp;               "location\_dest\_id": wh\_dst.lot\_stock\_id.id,

&nbsp;               "company\_id": self.company\_id.id,

&nbsp;           })

&nbsp;       self.env\["stock.move"].create(move\_vals\_list)



&nbsp;       # Confirmar y reservar si hay disponibilidad

&nbsp;       picking.action\_confirm()

&nbsp;       try:

&nbsp;           picking.action\_assign()

&nbsp;       except Exception:

&nbsp;           # Si no se puede asignar totalmente, sigue como parcialmente disponible

&nbsp;           pass

&nbsp;       return picking





class TransferRequestLine(models.Model):

&nbsp;   \_name = "transfer.request.line"

&nbsp;   \_description = "Línea de Solicitud de Transferencia"



&nbsp;   request\_id = fields.Many2one("transfer.request", string="Solicitud", required=True, ondelete="cascade")

&nbsp;   product\_id = fields.Many2one("product.product", string="Producto", required=True)

&nbsp;   description = fields.Char(string="Descripción")

&nbsp;   quantity = fields.Float(string="Cantidad", required=True, default=1.0)

&nbsp;   uom\_id = fields.Many2one("uom.uom", string="UdM", required=True, domain="\[('category\_id', '=', product\_uom\_category\_id)]")



&nbsp;   product\_uom\_category\_id = fields.Many2one(related="product\_id.uom\_id.category\_id", store=False, readonly=True)



&nbsp;   @api.onchange("product\_id")

&nbsp;   def \_onchange\_product\_id\_set\_uom(self):

&nbsp;       for rec in self:

&nbsp;           if rec.product\_id:

&nbsp;               rec.uom\_id = rec.product\_id.uom\_id





**## security/security.xml**





<?xml version="1.0" encoding="UTF-8"?>

<odoo>

&nbsp; <data noupdate="0">

&nbsp;   <record id="group\_transfer\_request\_user" model="res.groups">

&nbsp;     <field name="name">Transfer Requests User</field>

&nbsp;     <field name="category\_id" ref="base.module\_category\_inventory"/>

&nbsp;   </record>



&nbsp;   <record id="group\_transfer\_request\_manager" model="res.groups">

&nbsp;     <field name="name">Transfer Requests Manager</field>

&nbsp;     <field name="implied\_ids" eval="\[(4, ref('inventory\_transfer\_request.group\_transfer\_request\_user'))]"/>

&nbsp;     <field name="category\_id" ref="base.module\_category\_inventory"/>

&nbsp;   </record>

&nbsp; </data>

</odoo>





**## security/ir.model.access.csv**





id,name,model\_id:id,group\_id:id,perm\_read,perm\_write,perm\_create,perm\_unlink

access\_transfer\_request\_user,transfer.request.user,model\_transfer\_request,inventory\_transfer\_request.group\_transfer\_request\_user,1,1,1,0

access\_transfer\_request\_manager,transfer.request.manager,model\_transfer\_request,inventory\_transfer\_request.group\_transfer\_request\_manager,1,1,1,1

access\_transfer\_request\_line\_user,transfer.request.line.user,model\_transfer\_request\_line,inventory\_transfer\_request.group\_transfer\_request\_user,1,1,1,0

access\_transfer\_request\_line\_manager,transfer.request.line.manager,model\_transfer\_request\_line,inventory\_transfer\_request.group\_transfer\_request\_manager,1,1,1,1



> Nota: El model\_id:id se autogenera por Odoo a partir de \_name; si prefieres, crea explícitamente los ir.model en XML antes. Para la mayoría de casos no es necesario.







**## data/sequence.xml**





<?xml version="1.0" encoding="utf-8"?>

<odoo>

&nbsp; <data noupdate="1">

&nbsp;   <record id="seq\_transfer\_request" model="ir.sequence">

&nbsp;     <field name="name">Transfer Request</field>

&nbsp;     <field name="code">transfer.request</field>

&nbsp;     <field name="prefix">TRF%(y)s%(month)s-</field>

&nbsp;     <field name="padding">5</field>

&nbsp;     <field name="company\_id" eval="False"/>

&nbsp;   </record>

&nbsp; </data>

</odoo>

```



---



\## `data/mail\_template.xml` (opcional)



```xml

<?xml version="1.0" encoding="utf-8"?>

<odoo>

&nbsp; <data>

&nbsp;   <record id="mail\_template\_transfer\_request\_approved" model="mail.template">

&nbsp;     <field name="name">Transfer Request Approved</field>

&nbsp;     <field name="model\_id" ref="model\_transfer\_request"/>

&nbsp;     <field name="subject">Solicitud ${object.name} aprobada</field>

&nbsp;     <field name="email\_from">${(object.company\_id.email or 'noreply@example.com')|safe}</field>

&nbsp;     <field name="email\_to">${object.requested\_by\_id.partner\_id.email}</field>

&nbsp;     <field name="body\_html" type="html">

&nbsp;       <!\[CDATA\[

&nbsp;         <p>Hola ${object.requested\_by\_id.name},</p>

&nbsp;         <p>Tu solicitud <strong>${object.name}</strong> ha sido aprobada.</p>

&nbsp;         <p>Se creó el picking: <t t-if="object.picking\_id">

&nbsp;           <a t-att-href="'/web#id=%d\&model=stock.picking\&view\_type=form' % object.picking\_id.id">${object.picking\_id.name}</a>

&nbsp;         </t></p>

&nbsp;       ]]>

&nbsp;     </field>

&nbsp;   </record>

&nbsp; </data>

</odoo>

```



---



**## `views/menus.xml`**



```xml

<?xml version="1.0" encoding="UTF-8"?>

<odoo>

&nbsp; <menuitem id="menu\_transfer\_request\_root" name="Transferencias" parent="stock.menu\_stock\_root" sequence="40"/>



&nbsp; <menuitem id="menu\_transfer\_request" name="Solicitudes" parent="menu\_transfer\_request\_root" action="action\_transfer\_request" sequence="10"/>

</odoo>

```



---



**## `views/transfer\_request\_views.xml`**



```xml

<?xml version="1.0" encoding="utf-8"?>

<odoo>

&nbsp; <record id="view\_transfer\_request\_tree" model="ir.ui.view">

&nbsp;   <field name="name">transfer.request.tree</field>

&nbsp;   <field name="model">transfer.request</field>

&nbsp;   <field name="arch" type="xml">

&nbsp;     <tree>

&nbsp;       <field name="name"/>

&nbsp;       <field name="requested\_by\_id"/>

&nbsp;       <field name="source\_warehouse\_id"/>

&nbsp;       <field name="dest\_warehouse\_id"/>

&nbsp;       <field name="scheduled\_date"/>

&nbsp;       <field name="priority"/>

&nbsp;       <field name="state"/>

&nbsp;       <field name="picking\_id"/>

&nbsp;       <field name="total\_qty"/>

&nbsp;     </tree>

&nbsp;   </field>

&nbsp; </record>



&nbsp; <record id="view\_transfer\_request\_form" model="ir.ui.view">

&nbsp;   <field name="name">transfer.request.form</field>

&nbsp;   <field name="model">transfer.request</field>

&nbsp;   <field name="arch" type="xml">

&nbsp;     <form string="Solicitud de Transferencia" create="1">

&nbsp;       <header>

&nbsp;         <button name="action\_submit" type="object" string="Enviar" states="draft" class="oe\_highlight" groups="inventory\_transfer\_request.group\_transfer\_request\_user"/>

&nbsp;         <button name="action\_approve" type="object" string="Aprobar" states="draft,submitted" class="btn-primary" groups="inventory\_transfer\_request.group\_transfer\_request\_manager"/>

&nbsp;         <button name="action\_reject" type="object" string="Rechazar" states="submitted" groups="inventory\_transfer\_request.group\_transfer\_request\_manager"/>

&nbsp;         <button name="action\_mark\_done" type="object" string="Marcar como Completada" states="approved" attrs="{'invisible': \[('picking\_state','!=','done')]}"/>

&nbsp;         <button name="action\_cancel" type="object" string="Cancelar" states="draft,submitted,approved"/>

&nbsp;         <field name="state" widget="statusbar" statusbar\_visible="draft,submitted,approved,rejected,done,cancel"/>

&nbsp;       </header>

&nbsp;       <sheet>

&nbsp;         <div class="oe\_title">

&nbsp;           <h1>

&nbsp;             <field name="name" readonly="1"/>

&nbsp;           </h1>

&nbsp;         </div>

&nbsp;         <group>

&nbsp;           <group>

&nbsp;             <field name="requested\_by\_id"/>

&nbsp;             <field name="company\_id" groups="base.group\_multi\_company"/>

&nbsp;             <field name="scheduled\_date"/>

&nbsp;             <field name="priority"/>

&nbsp;           </group>

&nbsp;           <group>

&nbsp;             <field name="source\_warehouse\_id"/>

&nbsp;             <field name="dest\_warehouse\_id"/>

&nbsp;             <field name="picking\_id" readonly="1"/>

&nbsp;           </group>

&nbsp;         </group>

&nbsp;         <notebook>

&nbsp;           <page string="Líneas">

&nbsp;             <field name="line\_ids" context="{'default\_uom\_id': product\_uom\_id}">

&nbsp;               <tree editable="bottom">

&nbsp;                 <field name="product\_id"/>

&nbsp;                 <field name="description"/>

&nbsp;                 <field name="quantity"/>

&nbsp;                 <field name="uom\_id"/>

&nbsp;               </tree>

&nbsp;             </field>

&nbsp;           </page>

&nbsp;           <page string="Notas">

&nbsp;             <field name="note" placeholder="Instrucciones especiales, motivos, etc."/>

&nbsp;           </page>

&nbsp;           <page string="Chatter">

&nbsp;             <field name="message\_follower\_ids"/>

&nbsp;             <field name="activity\_ids"/>

&nbsp;             <field name="message\_ids"/>

&nbsp;           </page>

&nbsp;         </notebook>

&nbsp;       </sheet>

&nbsp;     </form>

&nbsp;   </field>

&nbsp; </record>



&nbsp; <record id="action\_transfer\_request" model="ir.actions.act\_window">

&nbsp;   <field name="name">Solicitudes de Transferencia</field>

&nbsp;   <field name="res\_model">transfer.request</field>

&nbsp;   <field name="view\_mode">tree,form,kanban,calendar,pivot,graph</field>

&nbsp;   <field name="help" type="html">

&nbsp;     <p>Cree y gestione solicitudes de transferencia entre bodegas. Al aprobar, se genera automáticamente un picking interno.</p>

&nbsp;   </field>

&nbsp; </record>

</odoo>

```



---



**## `README.md`**



```markdown

\# Inventory Transfer Request



Módulo para gestionar solicitudes de transferencia entre bodegas y generar pickings internos al aprobar.



\## Requisitos

\- Odoo 16 (CE/EE)

\- Módulos: base, mail, stock



\## Instalación

1\. Copiar la carpeta `inventory\_transfer\_request` en `addons/`.

2\. Actualizar la lista de aplicaciones.

3\. Instalar desde Apps.



\## Uso

\- Usuarios del grupo \*\*Transfer Requests User\*\* crean solicitudes (borrador → enviar).

\- Responsables del grupo \*\*Transfer Requests Manager\*\* aprueban o rechazan.

\- Al aprobar, se crea un \*\*stock.picking\*\* de tipo interno con movimientos por cada línea.

\- Validar el picking en Inventario. Al quedar en \*\*Hecho\*\*, presionar \*\*Marcar como Completada\*\* en la solicitud.



\## Seguridad

\- Dos grupos: User (crear/leer/escribir; sin borrar), Manager (CRUD completo y aprobar/rechazar).



\## Personalización

\- Añadir reglas de stock mínimo, rutas, restricciones por compañía, políticas de múltiple etapa de aprobación, etc.

```



---



\## Consideraciones y extensiones recomendadas



\* \*\*Multi-compañía\*\*: el campo `company\_id` ya está incluido. Añadir reglas de registro (`record rules`) si se requiere aislamiento.

\* \*\*Política de disponibilidad\*\*: antes de aprobar, podrías validar stock disponible en la bodega origen por producto/lote/paquete.

\* \*\*Lotes / Números de serie\*\*: ampliar la vista de picking para forzar captura. También podrías añadir un wizard previo a la aprobación para seleccionar lotes.

\* \*\*Múltiple aprobación\*\*: agregar estados intermedios (por ejemplo, finanzas/logística) y grupos adicionales.

\* \*\*Portal / Externo\*\*: publicar una vista portal para que otras sedes creen solicitudes sin acceso completo a Inventario.

\* \*\*Reportes\*\*: añadir vistas pivot/graph (ya habilitadas en `view\_mode`) y un PDF (QWeb) para imprimir la solicitud.

\* \*\*Automatizaciones\*\*: programar actividades si una solicitud está “submitted” por más de X horas.



---



\## Notas de compatibilidad Odoo 17



\* Revisa si tu `warehouse.int\_type\_id` se llama igual; en 17 normalmente se conserva. Si usas rutas avanzadas, quizá debas seleccionar el `picking\_type\_id` con una búsqueda por tipo = ‘internal’.

\* Algunas vistas han cambiado de estilo, pero el XML funciona con mínimas correcciones.



---



\## Checklist para subir a Odoo.sh / Producción



1\. Añadir el módulo a tu repo (Git) y pipeline de Odoo.sh.

2\. Incluir pruebas básicas (opcionales) con `odoo.tests.common`.

3\. Configurar \*\*Grupos\*\* y permisos de usuario.

4\. Verificar tipos de operación internos en cada bodega.

5\. Probar: crear solicitud → enviar → aprobar → validar picking → marcar completada.



---



\## Próximos pasos (personalización con tu bloc de notas)



\* Mapear tus campos específicos (prioridades, centros de costo, motivo de transferencia, adjuntos obligatorios, etc.).

\* Añadir validaciones (stock mínimo, topes por día, horarios de corte, flota de transporte, rutas inter-sucursal).

\* Integrar notificaciones por WhatsApp/Email/Teams según tus procesos.



