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

<pre>
<code>