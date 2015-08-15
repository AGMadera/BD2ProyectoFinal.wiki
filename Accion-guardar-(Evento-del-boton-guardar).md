<pre>
<code>
 Conexion c=new Conexion();
        try{
            Connection con=c.conectarse();
            CallableStatement callate=con.prepareCall("{call guardar_cine(?,?,?,?)}");
           
            callate.setString(1,nomPeli.getText());//tomar los valores de los text box
            callate.setString(2,genPeli.getText());
            callate.setString(3,clasPeli.getText());
            callate.setString(4,sinopsPeli.getText());
            
            con.close();
            
            Etiqueta_aviso.setText("EL producto se guardo");
        }catch(Exception ex){
            Etiqueta_aviso.setText(ex.getMessage());
        }

</pre>
</code>
Accion buscar

</code>                                    
</pre>
private void jButton4ActionPerformed(java.awt.event.ActionEvent evt) {                                         
        // TODO add your handling code here:
        
        try{
            Connection con=Conexion.conectarse();
            Statement st =con.createStatement();
            ResultSet res=st.executeQuery("SELECT * From PELICULA");
            int filas=0;
            while(res.next()){
                Integer id= res.getInt(1);
                String nombre=res.getString(2);
                String genero=res.getString(3);
                String clasificacion=res.getString(4);
                String sinopsis=res.getString(5);
                System.out.println("id"+id+"nombre"+nombre+"genero"+genero+"clasificacion"+clasificacion+"sinopsis"+sinopsis);
                filas++;
            }

            jTable2.setModel(new javax.swing.table.DefaultTableModel(new String[]{"id","nombre","genero","clasificacion","sinopsis"}, filas));
            ResultSet res2=st.executeQuery("SELECT * From PELICULA");
            int fila=0;
            while(res2.next()){
                Integer id= res2.getInt(1);
                String nombre=res2.getString(2);
                String genero=res.getString(3);
                String clasificacion=res.getString(4);
                String sinopsis=res.getString(5);
                jTable2.setValueAt(id, fila, 0);
                jTable2.setValueAt(nombre, fila, 1);
                jTable2.setValueAt(genero, fila, 2);
                jTable2.setValueAt(clasificacion, fila, 3);
                jTable2.setValueAt(sinopsis, fila, 4);
                
                fila++;
            }
        }catch(Exception e){

        }
        
        
        
    }    
</code>                                    
</pre>
Accion Actualizar

<pre>
<code>

Conexion c=new Conexion();
        try{
            Connection con=c.conectarse();
            CallableStatement callate=con.prepareCall("{call ACTUALIZAR_PELICULA(?,?,?,?,?)}");
            
            callate.setString(1,AcIdPeli.getText());
            callate.setString(2,AcNomPeli.getText());
            callate.setString(3,AcGenPeli.getText());
            callate.setString(4,AcClasPeli.getText());
            callate.setString(5,sinopsPeli1.getText());
            
            con.close();
            
            Etiqueta_aviso1.setText("La pelicula se actualizo");
        }catch(Exception ex){
         Etiqueta_aviso1.setText(ex.getMessage());
        }
</code>                                    
</pre>

Accion borrar
<pre>
<code>
  Conexion c=new Conexion();
        try{
            Connection con=c.conectarse();
            CallableStatement callate=con.prepareCall("{call BORRAR_PELICULA(?)}");
            
            callate.setString(1,AcIdPeli.getText());
            
            
            con.close();
            
            Etiqueta_aviso2.setText("La pelicula se borro");
        }catch(Exception ex){
         Etiqueta_aviso2.setText(ex.getMessage());
        }
</code>
</pre>
 
Conexion a la DB

<pre>
<code>
import java.sql.*;
public class Conexion {
    
    public static Connection conectarse()throws Exception{
        String url="jdbc:oracle:thin:@localhost:1521:ORCL";
       Class.forName("oracle.jdbc.OracleDriver");
       Connection con=DriverManager.getConnection(url,"system","Unitec2015");
       return con;
    }
    
}
</code>
</pre>
