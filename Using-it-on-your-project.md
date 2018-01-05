The project contains only one class that will be used, which is located in `System.BytePartition`. When created without argument, a new empty partition manager is created.

First, you will need to import it into your project. After compiling BytePartition, reference the output DLL to your project, so you can use it like:

    using System;
    ...
    // Creates a new manager without any partition
    BytePartition client = new BytePartition();

To learn about the methods and step-by-step to encoding/decoding, browse the wiki next door.