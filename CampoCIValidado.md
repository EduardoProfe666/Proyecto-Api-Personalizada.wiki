<img src="assets/img/banner.png" width="100%">

# CampoCIValidado:
Clase visual que permite el empleo de un `JFormattedTextField` modificado para
la validación en tiempo real del carnet de identidad. Una vez válido, extrae
información del mismo, dígase edad, fecha de nacimiento y sexo.

Esta clase hereda de `JFormattedTextField`.

> **Preview de Componente en la Prueba Visual:**
> <img src="assets/gif/ci.gif" width="100%">

## Índice de Contenido
- [Uso del CaretListener](#uso-del-caretlistener)
- [Constructores](#constructores)
- [Atributos de interés](#atributos-de-interés)
- [Métodos implementados](#métodos-de-interés-)
- [Ejemplo de Uso](#ejemplo-de-uso)
- [Código Fuente](#código-fuente)
- [Clases utilizadas (Importaciones)](#clases-utilizadas-importaciones)

## Uso del CaretListener:
Este componente permite validar en tiempo real el ci contenido en él. Para ello se 
debe añadir un `CaretListener` de la siguiente forma:
```java
campoCIValidado = new CampoCIValidado();
campoCIValidado.addCaretListener(new CaretListener() {

    @Override
    public void caretUpdate(CaretEvent e) {
        // Aquí va el código que se ejecutará cada
        // vez que se cambia el contenido del 
        // texto del componente.
    }
    
});
```

El componente permite extraer cierta información acerca de la persona que le pertenece 
el ci pasado, por lo que dentro del código del `CaretListener` podría extraerse la información 
de sexo, edad y fecha de nacimiento si el ci pasado es válido. **Ver [ejemplo](#ejemplo-de-uso)**.

## Constructores:

## Atributos de interés:

## Métodos de interés: 

## Ejemplo de Uso:
```java
// Permite crear un CampoCIValidado, el cual cuando tenga información correcta extraerá la fecha de nacimiento del mismo.
public class Prueba extends JFrame {

	private static final long serialVersionUID = 1L;
	private JPanel contentPane;
	private CampoCIValidado campoCIValidado;
	private JLabel fechaNac;

	public Prueba() throws ParseException {	
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setBounds(100, 100, 450, 300);
		contentPane = new JPanel();
		contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
		setContentPane(contentPane);
		contentPane.setLayout(null);
		
		campoCIValidado = new CampoCIValidado();
		campoCIValidado.addCaretListener(new CaretListener() {

			@Override
			public void caretUpdate(CaretEvent e) {
				if(campoCIValidado.getCiValido())
					fechaNac.setText("Fecha de Nacimiento: "+new SimpleDateFormat("dd/MM/yyyy").format(campoCIValidado.getFechaNacimientoCi()));
				else
					fechaNac.setText("CI no válido");
			}
			
		});
		campoCIValidado.setBounds(101, 151, 192, 40);
		contentPane.add(campoCIValidado);
		
		fechaNac = new JLabel("");
		fechaNac.setBounds(51, 34, 206, 55);
		contentPane.add(fechaNac);
		
	}
}
```
## Código Fuente:
```java
public class CampoCIValidado extends JFormattedTextField{
	private static final long serialVersionUID = 1L;
	private Date fechaMin;
	private Date fechaMax;
	private boolean ciValido;
	private Date fechaNacimientoCi;
	private Integer edad;
	private Character sexoChar;
	private String sexoString;
	
	public CampoCIValidado(final Date fechaMin, final Date fechaMax) throws ParseException{
		super(new MaskFormatter("###########"));
		ciValido=false;
		determinarDatos();
		setFechaMin(fechaMin);
		setFechaMax(fechaMax);
		setFocusLostBehavior(JFormattedTextField.PERSIST);
		setColumns(11);
		addCaretListener(new CaretListener() {
			public void caretUpdate(CaretEvent e) {
				ciValido=Validaciones.validarCI(getText().trim(), fechaMin, fechaMax);
				determinarDatos();
			}
		});
	}
	public CampoCIValidado() throws ParseException{
		this(null, null);
	}
	public Date getFechaMin() {
		return fechaMin;
	}
	public void setFechaMin(Date fechaMin) {
		if(this.fechaMax!=null && fechaMin!=null && fechaMin.after(this.fechaMax))
			throw new IllegalArgumentException();
			
		this.fechaMin = fechaMin==null ? fechaMin : (Date)fechaMin.clone();
	}
	public Date getFechaMax() {
		return fechaMax;
	}
	public void setFechaMax(Date fechaMax) {
		if(this.fechaMin!=null && fechaMax!=null && this.fechaMin.after(fechaMax))
			throw new IllegalArgumentException();
		
		this.fechaMax = fechaMax==null ? fechaMax : (Date)fechaMax.clone();
	}
	public boolean getCiValido(){
		return this.ciValido;
	}
	public Date getFechaNacimientoCi() {
		return fechaNacimientoCi;
	}
	public Integer getEdad() {
		return edad;
	}
	public Character getSexoChar() {
		return sexoChar;
	}
	public String getSexoString() {
		return sexoString;
	}
	private void determinarDatos(){
		String ci = this.getText();
			this.fechaNacimientoCi = this.ciValido ? Auxiliares.convertirFechaNacimientoCiDate(ci) : null ;
			this.edad = this.ciValido ? Auxiliares.determinarEdad(fechaNacimientoCi) : null ;
			this.sexoChar = this.ciValido ? Auxiliares.determinarSexo(ci) : null ;
			this.sexoString = this.ciValido ? Auxiliares.determinarSexoString(ci) : null ;
	}
}
```

## Clases utilizadas (Importaciones):
```java
import java.text.ParseException;
import java.util.Date;

import javax.swing.JFormattedTextField;
import javax.swing.event.CaretEvent;
import javax.swing.event.CaretListener;
import javax.swing.text.MaskFormatter;

import utilidades.Auxiliares;
import utilidades.Validaciones;
```
