# Creating partitions

### Creating an empty partition with an fixed size

This is used to create an new partition without any content but with an fixed size. The returned value is the partition's position in the manager.

    BytePartition manager = new BytePartition();
    // Creates an partition and stores it's position value
    int partition = manager.CreatePartition(1024 * 1024); // 1 KB

### Creating an new partition with an existing byte array/buffer

This is used to create an new partition with a existing content and size. The returned value is the partition's position in the manager.

    byte[] someByteArray = new byte[] {12, 63, 23, 200};
    BytePartition manager = new BytePartition();
    int partition = manager.CreatePartition(someByteArray);

# Modifying partitions

### Setting an single byte in specific position in one partition

Changing a byte in specified offset in a determinate partition position.

    byte[] someByteArray = new byte[] {12, 63, 23, 200};
    BytePartition manager = new BytePartition();
    int partition = manager.CreatePartition(someByteArray);
    //
    manager.ModifyPartition(partition, 1, 64); // sets byte 63 (index 1) to 64.