 
 Create:===>>create 'emp', 'personal data', 'professional data'
 
 ==================================================================================
 Read/View:==>>list
 
 ==================================================================================
 Insert/Update(Put):==>>
 
 Syntax: put ’<table name>’,’row1’,’<colfamily:colname>’,’<value>’
  put 'emp','1','personal data:name','raju'
  put 'emp','1','personal data:city','hyderabad'
 put 'emp','1','professional data:designation','manager'
 put 'emp','1','professional data:salary','50000'
 
 
 put 'emp','2','personal data:name','raju'
  put 'emp','2','personal data:city','Chenni'
 put 'emp','2','professional data:designation','Arch manager'
 put 'emp','2','professional data:salary','60000'
  
 Update:  put 'emp','row1','personal:city','Delhi'
 ==================================================================================
 get 'emp', '1'  // Read the specific reacord data
 Syntax: delete ‘<table name>’, ‘<row>’, ‘<column name >’, ‘<time stamp>’
 
 
 ==================================================================================
 
 
 deleteall ‘<table name>’, ‘<row>’,
 delete 'emp', '1', 'personal data:city',

 
 ==============================
 
 package com.imt.hbase.utils;

import java.io.IOException;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.hbase.HBaseConfiguration;
import org.apache.hadoop.hbase.client.Get;
import org.apache.hadoop.hbase.client.HTable;
import org.apache.hadoop.hbase.client.Result;
import org.apache.hadoop.hbase.util.Bytes;


public class RetriveData{

   public static void main(String[] args) throws IOException, Exception{
   
      // Instantiating Configuration class
      Configuration config = HBaseConfiguration.create();
      config.set("fs.defaultFS", "hdfs://localhost:8020");
      config.set("hbase.master", "localhost:60000"); 
      config.set("hbase.zookeeper.property.clientPort", "2181");
      // Instantiating HTable class
      HTable table = new HTable(config, "emp");

      // Instantiating Get class
      Get g = new Get(Bytes.toBytes("row1"));

      // Reading the data
      Result result = table.get(g);

      // Reading values from Result class object
      byte [] value = result.getValue(Bytes.toBytes("personal"),Bytes.toBytes("name"));

      byte [] value1 = result.getValue(Bytes.toBytes("personal"),Bytes.toBytes("city"));

      // Printing the values
      String name = Bytes.toString(value);
      String city = Bytes.toString(value1);
      
      System.out.println("name: " + name + " city: " + city);
   }
}