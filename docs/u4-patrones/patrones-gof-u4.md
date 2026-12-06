# Patrones GoF aplicados a PoliMarket (Unidad 4)

Borrador de los puntos 1 y 3 de la actividad sumativa. El código está en Java, el mismo lenguaje del
backend de la Entrega 2. Cada **Antes** es un fragmento real del repositorio y cada **Después** muestra
cómo quedaría con el patrón. No es código para ejecutar: se omiten imports, anotaciones de
persistencia y métodos sin relación con el patrón.

Los nombres de clases y métodos son los mismos de los diagramas de `docs/u4-patrones/diagramas/`.

## 1. Patrones seleccionados

| # | Patrón | Categoría GoF | Dónde se aplica | Diagrama |
|---|---|---|---|---|
| 1 | State | Comportamiento | Ciclo de vida de `Venta` | `patron-state` |
| 2 | Chain of Responsibility | Comportamiento | Validaciones de `VentasService.registrar` | `patron-chain-of-responsibility` |
| 3 | Observer | Comportamiento | Despacho y anulación: Ventas avisa, Bodega reacciona | `patron-observer` |
| 4 | Proxy (de protección) | Estructural | Acceso al inventario solo con aval de RH | `patron-proxy` |
| 5 | Factory Method | Creacional | Perfil de RH al registrar una cuenta según el rol | `patron-factory-method` |

El patrón **Facade** (`FachadaPoliMarket`) ya existía en el diseño de la Unidad 2. No se cuenta entre los
cinco, pero los patrones Proxy y Factory Method se apoyan en él.

---

## 2. Documentación de cada patrón

### 2.1 State: ciclo de vida de una venta

| Pregunta | Respuesta |
|---|---|
| **¿Cuál es el problema?** | Una venta pasa por los estados *pendiente de entrega*, *despachada* y *anulada*. Hoy el estado es un `enum` y cada operación pregunta en qué estado está con un `if` (`exigirPendiente()`). Las reglas de transición quedan repartidas entre métodos. Para agregar un estado nuevo (por ejemplo *en ruta* o *entregada*) hay que revisar todos los `if`, y un `if` olvidado permite una transición inválida. Por ejemplo, anular una venta ya despachada liberaría una reserva que Bodega ya consumió y dejaría el inventario inconsistente. |
| **¿Por qué el patrón ayuda?** | State encapsula en una clase el comportamiento que depende de cada estado, de modo que el objeto cambia de conducta al cambiar de estado (Gamma et al., 1994). Cada estado decide qué transiciones permite: una transición no definida simplemente no existe en esa clase. Un estado nuevo es una clase nueva y no se modifica el código que ya funciona (principio abierto/cerrado). |
| **¿Cómo se implementa?** | Se define la interfaz `EstadoVenta` con las operaciones que dependen del estado (`anular`, `despachar`). Hay una clase por estado: `VentaPendiente`, `VentaDespachada` y `VentaAnulada`. `Venta` (el *Context*) guarda una referencia a su estado y le delega las operaciones. En la base de datos se sigue guardando el nombre del estado; al cargar la venta se reconstruye el objeto de estado. |

**Antes** (`ventas/dominio/Venta.java`):

```java
private EstadoVenta estado = EstadoVenta.PENDIENTE_ENTREGA;   // enum

/** Solo una venta pendiente se puede anular; una despachada o ya anulada no. */
public void anular() {
    exigirPendiente();
    estado = EstadoVenta.ANULADA;
}

/** Solo una venta pendiente se despacha, y una sola vez. */
public void marcarDespachada() {
    exigirPendiente();
    estado = EstadoVenta.DESPACHADA;
}

private void exigirPendiente() {
    if (estado != EstadoVenta.PENDIENTE_ENTREGA) {
        throw ExcepcionNegocio.conflicto("ESTADO_INVALIDO", "La venta está " + estado + " y ya no se puede modificar.");
    }
}
```

**Después**:

```java
/** State: operaciones de la venta cuyo resultado depende del estado actual. */
public interface EstadoVenta {
    void anular(Venta venta);
    void despachar(Venta venta);
    String nombre();

    /** Reconstruye el estado a partir del nombre guardado en la base de datos. */
    static EstadoVenta desde(String nombre) {
        return switch (nombre) {
            case "PENDIENTE_ENTREGA" -> new VentaPendiente();
            case "DESPACHADA"        -> new VentaDespachada();
            case "ANULADA"           -> new VentaAnulada();
            default -> throw new IllegalArgumentException("Estado desconocido: " + nombre);
        };
    }
}

/** ConcreteState: el único estado desde el que se puede anular o despachar. */
class VentaPendiente implements EstadoVenta {
    public void anular(Venta venta)    { venta.cambiarEstado(new VentaAnulada()); }
    public void despachar(Venta venta) { venta.cambiarEstado(new VentaDespachada()); }
    public String nombre()             { return "PENDIENTE_ENTREGA"; }
}

/** ConcreteState final: ninguna transición es válida. VentaAnulada es igual con su propio nombre. */
class VentaDespachada implements EstadoVenta {
    public void anular(Venta venta)    { throw invalido("anular"); }
    public void despachar(Venta venta) { throw invalido("despachar"); }
    public String nombre()             { return "DESPACHADA"; }

    private ExcepcionNegocio invalido(String accion) {
        return ExcepcionNegocio.conflicto("ESTADO_INVALIDO", "No se puede " + accion + " una venta despachada.");
    }
}

/** Context: delega en su estado; ya no pregunta "¿en qué estado estoy?". */
public class Venta {
    private String nombreEstado = "PENDIENTE_ENTREGA";   // columna "estado" en la base de datos
    private EstadoVenta estado;                          // objeto de estado, no se persiste

    public void anular()    { estado().anular(this); }
    public void despachar() { estado().despachar(this); }

    /** Solo los estados llaman a este método (visibilidad de paquete). */
    void cambiarEstado(EstadoVenta nuevo) {
        this.estado = nuevo;
        this.nombreEstado = nuevo.nombre();
    }

    public String getEstado() { return nombreEstado; }

    private EstadoVenta estado() {
        if (estado == null) {
            estado = EstadoVenta.desde(nombreEstado);
        }
        return estado;
    }
}
```

El `switch` de `EstadoVenta.desde()` es el único punto que conoce todos los estados y solo traduce el
nombre guardado. Las reglas de negocio quedan en cada clase de estado.

---

### 2.2 Chain of Responsibility: validaciones al registrar una venta

| Pregunta | Respuesta |
|---|---|
| **¿Cuál es el problema?** | Antes de registrar una venta se valida que el vendedor tenga aval de RH, que los datos estén completos, que el cliente exista y que los productos existan. Hoy esas cuatro reglas están seguidas al inicio de un único método, `registrar()`, mezcladas con el cálculo del total y la reserva. En la Unidad 2 estas reglas solo aparecían como una nota de texto en el diagrama de clases. Cada regla nueva, como un tope de crédito o una zona de venta permitida, obliga a modificar el mismo método, y las reglas no se pueden probar por separado. |
| **¿Por qué el patrón ayuda?** | Chain of Responsibility pasa una solicitud por una cadena de manejadores, y cada uno decide si la atiende o la entrega al siguiente (Gamma et al., 1994). Cada regla queda en su propia clase, se puede probar sola y se reutiliza en otros flujos, como una cotización. Agregar o reordenar reglas es cambiar el armado de la cadena, no el servicio. La regla que antes era una nota del diagrama ahora forma parte del diseño. |
| **¿Cómo se implementa?** | Una clase abstracta `ValidadorVenta` (el *Handler*) guarda la referencia al siguiente eslabón. Su método `validar()` ejecuta `comprobar()` y, si no hubo error, continúa con el siguiente. Cada regla es un *ConcreteHandler* que solo implementa `comprobar()`. El primer eslabón que falla lanza una `ExcepcionNegocio` y corta la cadena. La cadena se arma una sola vez en la configuración y se inyecta en `VentasService` (el *Client*). |

**Antes** (`ventas/aplicacion/VentasService.java`):

```java
public VentaDto registrar(long vendedorId, NuevaVenta n) {
    if (!autorizacion.estaAutorizado(vendedorId)) {
        throw ExcepcionNegocio.sinPermiso("VENDEDOR_SIN_AVAL", "El vendedor no tiene aval vigente.");
    }
    if (n == null || n.direccionEntrega() == null || n.direccionEntrega().isBlank()
            || n.productos() == null || n.productos().isEmpty()) {
        throw ExcepcionNegocio.datosInvalidos("La venta requiere cliente, dirección de entrega y al menos un producto.");
    }
    if (clientes.consultarCliente(n.clienteId()).isEmpty()) {
        throw ExcepcionNegocio.noEncontrado("No se encontró el cliente.");
    }
    // ... consulta de productos, validación de existencia, cálculo del total y reserva
}
```

**Después**:

```java
/** Handler: un eslabón de la cadena de validación de una venta. */
public abstract class ValidadorVenta {
    private ValidadorVenta siguiente;

    /** Enlaza el siguiente eslabón y lo devuelve para encadenar llamadas. */
    public ValidadorVenta enlazar(ValidadorVenta siguiente) {
        this.siguiente = siguiente;
        return siguiente;
    }

    /** Valida este eslabón y, si no falla, pasa la solicitud al siguiente. */
    public void validar(long idVendedor, NuevaVenta venta) {
        comprobar(idVendedor, venta);
        if (siguiente != null) {
            siguiente.validar(idVendedor, venta);
        }
    }

    /** Regla concreta: lanza ExcepcionNegocio si no se cumple. */
    protected abstract void comprobar(long idVendedor, NuevaVenta venta);
}

/** ConcreteHandler: solo un vendedor con aval aprobado por RH puede vender. */
class ValidarAval extends ValidadorVenta {
    private final IAutorizacion autorizacion;

    ValidarAval(IAutorizacion autorizacion) { this.autorizacion = autorizacion; }

    @Override
    protected void comprobar(long idVendedor, NuevaVenta venta) {
        if (!autorizacion.estaAutorizado(idVendedor)) {
            throw ExcepcionNegocio.sinPermiso("VENDEDOR_SIN_AVAL", "El vendedor no tiene aval vigente.");
        }
    }
}

/** ConcreteHandler: el cliente de la venta debe existir. ValidarDatos y ValidarProductos siguen la misma forma. */
class ValidarCliente extends ValidadorVenta {
    private final IClientes clientes;

    ValidarCliente(IClientes clientes) { this.clientes = clientes; }

    @Override
    protected void comprobar(long idVendedor, NuevaVenta venta) {
        if (clientes.consultarCliente(venta.clienteId()).isEmpty()) {
            throw ExcepcionNegocio.noEncontrado("No se encontró el cliente.");
        }
    }
}

/** Armado de la cadena: Aval → Datos → Cliente → Productos. */
@Configuration
class ConfiguracionValidacionVenta {
    @Bean
    ValidadorVenta validadorVenta(IAutorizacion autorizacion, IClientes clientes, IInventario inventario) {
        ValidadorVenta primero = new ValidarAval(autorizacion);
        primero.enlazar(new ValidarDatos())
               .enlazar(new ValidarCliente(clientes))
               .enlazar(new ValidarProductos(inventario));
        return primero;
    }
}

/** Client: ya no conoce las reglas, solo el primer eslabón. */
class VentasService implements IVentas {
    private final ValidadorVenta validador;

    public VentaDto registrar(long vendedorId, NuevaVenta n) {
        validador.validar(vendedorId, n);
        // ... cálculo del total y reserva, sin cambios
    }
}
```

La reserva en Bodega sigue siendo la garantía final de disponibilidad. Si entre la validación y la
reserva otro vendedor toma el stock, `reservar()` lanza `STOCK_INSUFICIENTE` y la venta se revierte
completa.

---

### 2.3 Observer: Ventas avisa y Bodega reacciona

| Pregunta | Respuesta |
|---|---|
| **¿Cuál es el problema?** | Cuando una venta se despacha o se anula, Bodega debe consumir o liberar la reserva de inventario. Hoy quien origina el cambio llama a Bodega directamente. `EntregasService` llama primero a Ventas y luego a Bodega, y `VentasService.anular()` llama a Bodega para liberar. Por eso Entregas depende de `IInventario` aunque su trabajo es solo despachar, y cada nuevo interesado en esos cambios (por ejemplo, notificar al cliente o actualizar indicadores de ventas) obligaría a modificar esos servicios. |
| **¿Por qué el patrón ayuda?** | Observer define una dependencia de uno a muchos: cuando un objeto cambia, todos sus dependientes son notificados sin que el emisor sepa quiénes son (Gamma et al., 1994). Ventas solo publica que la venta se despachó o se anuló, y Bodega reacciona. Entregas deja de depender de Bodega, y un nuevo interesado se agrega suscribiendo un observador, sin tocar Ventas ni Entregas. Los eventos se ubican en un paquete compartido, así que Bodega tampoco pasa a depender de Ventas. |
| **¿Cómo se implementa?** | `PublicadorEventos` (el *Subject*) mantiene la lista de observadores. `ObservadorVenta` (el *Observer*) define `notificar()`. Los eventos `VentaDespachadaEvento` y `VentaAnuladaEvento` llevan los datos necesarios. `ReservaObservador` (el *ConcreteObserver*, en Bodega) consume o libera la reserva según el evento. La notificación es **síncrona y dentro de la misma transacción**: si Bodega falla, también se revierte el cambio en Ventas, igual que en la Unidad 2. En Spring, el mismo patrón se puede implementar con `ApplicationEventPublisher` y `@EventListener`. |

**Antes** (`entregas/aplicacion/EntregasService.java` y `ventas/aplicacion/VentasService.java`):

```java
// EntregasService: Entregas coordina a Ventas y a Bodega
public EntregaDto despachar(long ventaId, long usuarioId) {
    VentaPendienteDto venta = ventas.marcarDespachada(ventaId);
    ReservaDto reserva = inventario.consumirReserva(ventaId, usuarioId);   // depende de IInventario
    Entrega entrega = entregas.save(new Entrega(ventaId, Instant.now(reloj), venta.direccionEntrega(),
            venta.cliente(), usuarioId));
    return new EntregaDto(entrega.getId(), ventaId, entrega.getEstado(), reserva.estado());
}

// VentasService: Ventas llama a Bodega para liberar la reserva
public VentaDto anular(long ventaId, long vendedorId) {
    Venta venta = ventas.bloquear(ventaId).orElseThrow(...);
    venta.anular();
    ReservaDto reserva = inventario.liberarReserva(ventaId);
    return new VentaDto(ventaId, venta.getEstado(), venta.getTotal(), reserva.estado());
}
```

**Después**:

```java
/** Evento base: qué venta cambió y cuándo. */
public abstract class EventoVenta {
    private final long idVenta;
    private final Instant fecha;
    // constructor y getters
}

public final class VentaDespachadaEvento extends EventoVenta {
    private final long idUsuario;   // quién despachó, para el movimiento de inventario
}

public final class VentaAnuladaEvento extends EventoVenta { }

/** Observer */
public interface ObservadorVenta {
    void notificar(EventoVenta evento);
}

/** Subject: notifica a los suscritos de forma síncrona, en la misma transacción. */
public class PublicadorEventos {
    private final List<ObservadorVenta> observadores = new ArrayList<>();

    public void suscribir(ObservadorVenta observador) { observadores.add(observador); }

    public void publicar(EventoVenta evento) {
        for (ObservadorVenta observador : observadores) {
            observador.notificar(evento);
        }
    }
}

/** ConcreteObserver (Bodega): reacciona a los cambios de la venta. */
class ReservaObservador implements ObservadorVenta {
    private final InventarioService inventario;

    ReservaObservador(InventarioService inventario, PublicadorEventos publicador) {
        this.inventario = inventario;
        publicador.suscribir(this);
    }

    @Override
    public void notificar(EventoVenta evento) {
        if (evento instanceof VentaDespachadaEvento despachada) {
            inventario.consumirReserva(despachada.getIdVenta(), despachada.getIdUsuario());
        } else if (evento instanceof VentaAnuladaEvento anulada) {
            inventario.liberarReserva(anulada.getIdVenta());
        }
    }
}

// VentasService: cambia la venta y publica; no conoce a Bodega para esto
public VentaPendienteDto marcarDespachada(long ventaId, long usuarioId) {
    Venta venta = ventas.bloquear(ventaId).orElseThrow(...);
    venta.despachar();                                   // State
    publicador.publicar(new VentaDespachadaEvento(ventaId, Instant.now(reloj), usuarioId));
    return aPendientes(List.of(venta)).get(0);
}

// EntregasService: ya no depende de IInventario
public EntregaDto despachar(long ventaId, long usuarioId) {
    VentaPendienteDto venta = ventas.marcarDespachada(ventaId, usuarioId);
    Entrega entrega = entregas.save(new Entrega(ventaId, Instant.now(reloj), venta.direccionEntrega(),
            venta.cliente(), usuarioId));
    return new EntregaDto(entrega.getId(), ventaId, entrega.getEstado());
}
```

Ventas sigue dependiendo de `IInventario` para **reservar** al registrar la venta. Esa llamada no puede
ser un evento, porque la venta debe fallar en el momento si no hay stock.

---

### 2.4 Proxy de protección: acceso al inventario solo con aval

| Pregunta | Respuesta |
|---|---|
| **¿Cuál es el problema?** | Un vendedor sin aval de Recursos Humanos no debe usar los sistemas. Hoy la fachada cumple esa regla llamando a `exigirAvalSiEsVendedor(usuario)` al inicio de seis métodos: disponibilidad, clientes (listar, registrar y actualizar) y terceros (buscar y registrar). Es una regla de seguridad repetida, y cada método nuevo que exponga datos a los vendedores debe acordarse de llamarla. Si alguien la olvida, un vendedor sin aval accede a la información y el error no se nota hasta que ocurre. |
| **¿Por qué el patrón ayuda?** | Un proxy de protección es un sustituto que implementa la misma interfaz que el objeto real y controla el acceso antes de delegar (Gamma et al., 1994). La verificación queda en un solo lugar y es imposible saltársela, porque la fachada solo recibe el proxy. Además, la fachada vuelve a ser solo un punto de entrada que coordina, como establece el patrón Facade, y no mezcla reglas de seguridad. |
| **¿Cómo se implementa?** | `ProxyInventarioAutorizado` implementa `IInventario` (el *Subject*), guarda una referencia a `InventarioService` (el *RealSubject*) y antes de delegar llama a `exigirAval()`, que consulta `IAutorizacion`. El usuario se obtiene de `SesionActual`, de modo que la interfaz `IInventario` no cambia. Se inyecta el proxy en la fachada (el *Client*). Se muestra el proxy de inventario; los de `IClientes` e `ITerceros` siguen la misma forma. Las operaciones exclusivas de Bodega, como crear productos, delegan directamente porque ya las protege el control de acceso por rol. |

**Antes** (`fachada/FachadaPoliMarket.java`):

```java
/** Quien consulta disponibilidad: Bodega, o un vendedor con aval vigente. */
public List<DisponibilidadDto> listarDisponibilidad(UsuarioSesion usuario) {
    exigirAvalSiEsVendedor(usuario);          // se repite en 6 métodos de la fachada
    return inventario.listarDisponibilidad();
}

private void exigirAvalSiEsVendedor(UsuarioSesion usuario) {
    if (usuario.getRol() != RolUsuario.VENDEDOR) {
        return;
    }
    boolean autorizado = personal.consultarVendedorPorTercero(usuario.getTerceroId())
            .map(v -> autorizacion.estaAutorizado(v.id()))
            .orElse(false);
    if (!autorizado) {
        throw ExcepcionNegocio.sinPermiso("VENDEDOR_SIN_AVAL", "El vendedor no tiene aval vigente.");
    }
}
```

**Después**:

```java
/** Datos del usuario autenticado en la petición actual (los resuelve Spring Security). */
public interface SesionActual {
    boolean esVendedor();
    long idVendedor();
}

/** Proxy: misma interfaz que el inventario real; verifica el aval antes de delegar. */
class ProxyInventarioAutorizado implements IInventario {
    private final IInventario real;
    private final IAutorizacion autorizacion;
    private final SesionActual sesion;

    ProxyInventarioAutorizado(IInventario real, IAutorizacion autorizacion, SesionActual sesion) {
        this.real = real;
        this.autorizacion = autorizacion;
        this.sesion = sesion;
    }

    @Override
    public List<DisponibilidadDto> listarDisponibilidad() {
        exigirAval();
        return real.listarDisponibilidad();
    }

    @Override
    public List<ProductoDto> consultarProductos(Collection<Long> ids) {
        exigirAval();
        return real.consultarProductos(ids);
    }

    // Operaciones exclusivas de Bodega: delegan sin verificar aval.
    @Override
    public ProductoDto crearProducto(NuevoProducto producto) {
        return real.crearProducto(producto);
    }

    /** Un vendedor sin aval aprobado no pasa; los demás roles no se ven afectados. */
    private void exigirAval() {
        if (sesion.esVendedor() && !autorizacion.estaAutorizado(sesion.idVendedor())) {
            throw ExcepcionNegocio.sinPermiso("VENDEDOR_SIN_AVAL", "El vendedor no tiene aval vigente.");
        }
    }
}

/** Client: la fachada usa IInventario como siempre y no sabe que hay un control. */
public class FachadaPoliMarket {
    private final IInventario inventario;   // recibe el proxy

    public List<DisponibilidadDto> listarDisponibilidad() {
        return inventario.listarDisponibilidad();
    }
}
```

En la configuración se registra el proxy con un nombre propio (por ejemplo,
`@Qualifier("inventarioAutorizado")`) y se inyecta solo en la fachada. Así `ReservaObservador` y los
procesos internos siguen usando el inventario real.

---

### 2.5 Factory Method: perfil de Recursos Humanos según el rol de la cuenta

| Pregunta | Respuesta |
|---|---|
| **¿Cuál es el problema?** | Al registrar una cuenta, además del usuario se crea el perfil de RH que corresponde al rol. Un vendedor se crea con aval pendiente, y el personal de Bodega o de Entregas se crea como empleado con su cargo. Hoy `registrarCuenta()` decide qué crear con un `switch` por rol dentro de la fachada. Un rol nuevo, como un supervisor, obliga a modificar la fachada y el `switch`, y la fachada termina sabiendo cómo se construye cada perfil de RH, que no es su responsabilidad. |
| **¿Por qué el patrón ayuda?** | Factory Method define una interfaz para crear un objeto y deja que las subclases decidan qué clase concreta instanciar (Gamma et al., 1994). El proceso común (crear el usuario y luego el perfil) se escribe una sola vez, y lo que varía (qué perfil se crea) queda en cada fábrica. Un rol nuevo es una fábrica nueva: la fachada no se modifica. |
| **¿Cómo se implementa?** | `FabricaPerfil` (el *Creator*) implementa `crearCuenta()`, que crea el usuario y llama al método de fábrica abstracto `crearPerfil()`. `FabricaVendedor`, `FabricaBodega` y `FabricaEntregas` (los *ConcreteCreator*) implementan `crearPerfil()` y devuelven un `Empleado` o un `Vendedor` (el *Product* y el *ConcreteProduct*). La fachada recibe todas las fábricas, las indexa por rol en un mapa y usa la que corresponde. |

**Antes** (`fachada/FachadaPoliMarket.java`):

```java
public CuentaCreadaDto registrarCuenta(long terceroId, String correo, String contrasena, RolUsuario rol) {
    // ... validación del rol y del tercero
    UsuarioDto cuenta = autenticacion.crearUsuario(new NuevoUsuario(terceroId, correo, contrasena, rol));
    return switch (rol) {
        case VENDEDOR -> {
            VendedorDto vendedor = personal.registrarVendedor(terceroId, null);
            yield conVendedor(cuenta, vendedor);
        }
        case BODEGA -> {
            personal.registrarEmpleado(terceroId, "Bodega");
            yield conVendedor(cuenta, null);
        }
        case ENTREGAS -> {
            personal.registrarEmpleado(terceroId, "Entregas");
            yield conVendedor(cuenta, null);
        }
        default -> throw new IllegalStateException("Rol no permitido: " + rol);
    };
}
```

**Después**:

```java
/** Creator: el proceso es igual para todos; el perfil lo decide cada subclase. */
public abstract class FabricaPerfil {
    private final IAutenticacion autenticacion;

    protected FabricaPerfil(IAutenticacion autenticacion) { this.autenticacion = autenticacion; }

    public CuentaCreadaDto crearCuenta(long idTercero, String correo, String clave) {
        UsuarioDto cuenta = autenticacion.crearUsuario(new NuevoUsuario(idTercero, correo, clave, rol()));
        Empleado perfil = crearPerfil(idTercero);          // método de fábrica
        return CuentaCreadaDto.de(cuenta, perfil);
    }

    public abstract RolUsuario rol();

    /** Factory Method: cada rol crea su propio perfil de RH. */
    protected abstract Empleado crearPerfil(long idTercero);
}

/** ConcreteCreator: el vendedor nace con un aval PENDIENTE; aprobarlo es un paso aparte. */
class FabricaVendedor extends FabricaPerfil {
    private final EmpleadoRepositorio empleados;

    public RolUsuario rol() { return RolUsuario.VENDEDOR; }

    @Override
    protected Empleado crearPerfil(long idTercero) {
        Vendedor vendedor = new Vendedor(idTercero);
        vendedor.solicitarAval();
        return empleados.save(vendedor);
    }
}

/** ConcreteCreator: FabricaEntregas es igual con el cargo "Entregas". */
class FabricaBodega extends FabricaPerfil {
    private final EmpleadoRepositorio empleados;

    public RolUsuario rol() { return RolUsuario.BODEGA; }

    @Override
    protected Empleado crearPerfil(long idTercero) {
        return empleados.save(new Empleado(idTercero, "Bodega"));
    }
}

/** La fachada busca la fábrica del rol; ya no tiene switch. */
public class FachadaPoliMarket {
    private final Map<RolUsuario, FabricaPerfil> fabricas;

    /** Spring entrega todas las fábricas registradas; se indexan por su rol. */
    public FachadaPoliMarket(List<FabricaPerfil> fabricas /* , demás interfaces */) {
        this.fabricas = fabricas.stream()
                .collect(Collectors.toMap(FabricaPerfil::rol, Function.identity()));
    }

    @Transactional
    public CuentaCreadaDto registrarCuenta(long terceroId, String correo, String clave, RolUsuario rol) {
        FabricaPerfil fabrica = fabricas.get(rol);
        if (fabrica == null) {
            throw ExcepcionNegocio.datosInvalidos("Recursos Humanos solo puede asignar los roles VENDEDOR, BODEGA o ENTREGAS.");
        }
        // ... validación del tercero, sin cambios
        return fabrica.crearCuenta(terceroId, correo, clave);
    }
}
```

La lista de roles permitidos deja de estar escrita en la fachada: son los roles que tienen fábrica.

---

## 3. Comparación entre el diseño de la Unidad 2 y el de la Unidad 4

| Aspecto | Unidad 2 | Unidad 4 | Mejora |
|---|---|---|---|
| Estado de la venta | `enum` y `if` en cada operación | Una clase por estado (State) | Las transiciones inválidas no existen; un estado nuevo no toca los demás |
| Reglas para registrar una venta | Nota de texto en el diagrama y `if` seguidos en `registrar()` | Cadena de validadores (Chain of Responsibility) | Reglas probables por separado y extensibles sin modificar el servicio |
| Despacho y anulación | Entregas y Ventas llaman a Bodega directamente | Ventas publica un evento y Bodega lo atiende (Observer) | Se elimina la dependencia Entregas → IInventario; nuevos interesados sin cambios |
| Control del aval del vendedor | `exigirAvalSiEsVendedor()` repetido en 6 métodos de la fachada | Proxy de protección sobre las interfaces | La regla está en un solo lugar y no se puede olvidar |
| Creación del perfil de RH | `switch` por rol en la fachada | Una fábrica por rol (Factory Method) | Un rol nuevo es una clase nueva; la fachada no cambia |
| Diagrama de componentes | 5 dependencias entre componentes de área | Se elimina Entregas → IInventario; se agregan CompEventos y el proxy | Menor acoplamiento directo entre áreas |

## Referencias

Gamma, E., Helm, R., Johnson, R. y Vlissides, J. (1994). *Design patterns: Elements of reusable
object-oriented software*. Addison-Wesley.

Guerrero, C., Suárez, J. y Gutiérrez, L. (2013). Patrones de diseño GoF (The Gang of Four) en el
contexto de procesos de desarrollo de aplicaciones orientadas a la web. *Información Tecnológica,
24*(3), 103-114.

Object Management Group. (2017). *Unified Modeling Language (UML), version 2.5.1*. OMG.
