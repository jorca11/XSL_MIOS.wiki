# APUNTES DE XSL - CLASE# 
## EJERCICIO DE LECTURA DE UN XML CON for-each
## XML
<?xml version="1.0" ?>
<?xml-stylesheet type="html/xsl" href="notas_completo.xsl"?>
<notas xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="notas_completo3.xsd">
    <alumno convocatoria="Sept">
		<nombre>Belén</nombre>
		<apellidos>Bautista</apellidos>
		<NIA>2220011</NIA>
		<nota-teoria>5.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>7</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Sara</nombre>
		<apellidos>Bosch</apellidos>
		<NIA>2220012</NIA>
		<nota-teoria>6.5</nota-teoria>
		<nota-practica>7.0</nota-practica>
		<nota-final>6.75</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Rafael</nombre>
		<apellidos>Fernándezz</apellidos>
		<NIA>2220013</NIA>
		<nota-teoria>7.0</nota-teoria>
		<nota-practica>7.5</nota-practica>
		<nota-final>7.25</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Antonio</nombre>
		<apellidos>Fuentes-Robles</apellidos>
		<NIA>2220014</NIA>
		<nota-teoria>6.0</nota-teoria>
		<nota-practica>10.0</nota-practica>
		<nota-final>8</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Manuel</nombre>
		<apellidos>Galán</apellidos>
		<NIA>2220015</NIA>
		<nota-teoria>6.0</nota-teoria>
		<nota-practica>8.5</nota-practica>
		<nota-final>7.25</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Juan Antonio</nombre>
		<apellidos>García</apellidos>
		<NIA>2220016</NIA>
		<nota-teoria>5.0</nota-teoria>
		<nota-practica>5.5</nota-practica>
		<nota-final>5.25</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Fernando</nombre>
		<apellidos>Gonzálezz</apellidos>
		<NIA>2220017</NIA>
		<nota-teoria>7.0</nota-teoria>
		<nota-practica>7.0</nota-practica>
		<nota-final>7.0</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>José Luis</nombre>
		<apellidos>López</apellidos>
		<NIA>2220018</NIA>
		<nota-teoria>8.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>8.5</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Juan Manuel</nombre>
		<apellidos>Macarro</apellidos>
		<NIA>2220019</NIA>
		<nota-teoria>6.5</nota-teoria>
		<nota-practica>8.0</nota-practica>
		<nota-final>7.25</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>José Manuel</nombre>
		<apellidos>Marchena</apellidos>
		<NIA>230000010</NIA>
		<nota-teoria>9.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>9.0</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>María</nombre>
		<apellidos>Márquez</apellidos>
		<NIA>230000011</NIA>
		<nota-teoria>8.0</nota-teoria>
		<nota-practica>8.0</nota-practica>
		<nota-final>8.0</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Ricardo</nombre>
		<apellidos>Martín</apellidos>
		<NIA>230000012</NIA>
		<nota-teoria>6.5</nota-teoria>
		<nota-practica>6.5</nota-practica>
		<nota-final>6.5</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Álvaro</nombre>
		<apellidos>Martínez</apellidos>
		<NIA>230000013</NIA>
		<nota-teoria>8.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>8.5</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Francisco</nombre>
		<apellidos>Morón</apellidos>
		<NIA>230000014</NIA>
		<nota-teoria>7.0</nota-teoria>
		<nota-practica>6.0</nota-practica>
		<nota-final>6.5</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Sergio</nombre>
		<apellidos>Naranjo</apellidos>
		<NIA>230000015</NIA>
		<nota-teoria>8.0</nota-teoria>
		<nota-practica>7.0</nota-practica>
		<nota-final>7.5</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Claudio</nombre>
		<apellidos>Nuñez</apellidos>
		<NIA>230000016</NIA>
		<nota-teoria>9.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>9.0</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Francisco Javier</nombre>
		<apellidos>Payán</apellidos>
		<NIA>230000017</NIA>
		<nota-teoria>5.0</nota-teoria>
		<nota-practica>6.0</nota-practica>
		<nota-final>5.5</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Antonio</nombre>
		<apellidos>Rios</apellidos>
		<NIA>230000018</NIA>
		<nota-teoria>10.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>9.5</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Roque</nombre>
		<apellidos>Rodríguez</apellidos>
		<NIA>230000019</NIA>
		<nota-teoria>6.0</nota-teoria>
		<nota-practica>7.0</nota-practica>
		<nota-final>6.5</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Alfonso</nombre>
		<apellidos>Sanabria</apellidos>
		<NIA>24000000</NIA>
		<nota-teoria>5.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>7.0</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Miguel</nombre>
		<apellidos>Torres</apellidos>
		<NIA>24000001</NIA>
		<nota-teoria>6.0</nota-teoria>
		<nota-practica>8.0</nota-practica>
		<nota-final>7.0</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Jorge</nombre>
		<apellidos>Torres</apellidos>
		<NIA>24000002</NIA>
		<nota-teoria>6.0</nota-teoria>
		<nota-practica>10.0</nota-practica>
		<nota-final>8.0</nota-final>
	</alumno>
	<alumno convocatoria="Sept">
		<nombre>Pedro</nombre>
		<apellidos>Valor</apellidos>
		<NIA>24000003</NIA>
		<nota-teoria>7.0</nota-teoria>
		<nota-practica>9.0</nota-practica>
		<nota-final>8.0</nota-final>
	</alumno>
	<alumno convocatoria="Jun">
		<nombre>Jose María</nombre>
		<apellidos>Vilariño</apellidos>
		<NIA>24000004</NIA>
		<nota-teoria>4.0</nota-teoria>
		<nota-practica>3.0</nota-practica>
		<nota-final>3.5</nota-final>
	</alumno>
</notas>

## xsl del ejemplo anterior

<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
<xsl:template match="/">
    <html>
        <head>
            <title>Resultado HTML</title>
        </head>
        <body border="2">
        <h1> RELACIÓN DE NOTAS DEL ALUMNADO</h1>
            <ul>
                <xsl:for-each select="notas/alumno">
                    <li>
                      <b>NIA: </b> <xsl:value-of select="NIA"/>  <i>   Convocatoria:</i> <xsl:value-of select="./@convocatoria"/>
                        <ul>
                            <li>
                                Nombre: <xsl:value-of select="nombre"/>
                            </li>
                             <li>
                               Apellidos:  <xsl:value-of select="apellidos"/>
                            </li>
                            <li>
                              Notas:
                              <ul>
                              <li>  Teoria: <xsl:value-of select="nota-teoria"/>  </li>
                               <li> Práctica: <xsl:value-of select="nota-practica"/> </li>
                                <li> Final:  <xsl:value-of select="nota-final"/> </li>
                              </ul>
                                                              
                            </li>
                        </ul>
                    </li>
                    <hr/>
                </xsl:for-each>
                <hr/>
            </ul>
        </body>
    </html>
</xsl:template>
</xsl:stylesheet>