!! used in the previous repository !!
To Do List due to Thursday 22/12/2016
Remal is assigned to study the use case of the project and use one appropriate tool to create it. 
Sally is assigned to study the classes and create the ump diagram
Zeina is assigned to study different test cases and write them.


Remal add this package MultiP;
public class ReadSeqFileTest { Public void oneEmptyFile() throws IOException { InputStream sequence = new ByteArrayInputStream(new byte[]{0,0,0,0});
    Assert.assertArrayEquals("ZeroFile",
            ReadSeqFile.readOneFile(sequence), new byte[0]);

    Assert.assertEquals("didn't read all four bytes",
            sequence.read(), -1);

    Assert.assertNull( "NoSeq",
            ReadSeqFile.readOneFile(sequence) );
}
}



Change our classes depends on the new update . and read the related papers. 
We have to submit on 21-Jan . 
----------------------------------------------------------------------------------------
Agreed on meeting on Saturday to finalize our project proposal and to manage how we will finish the change required 



---------------------------------

Postpone the meeting until  Today's 16-1 after the class , to manage the tasks between each other in the final report and share the final classes with each other . 


-----------------------------------------