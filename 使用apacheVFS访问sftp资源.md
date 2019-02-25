正常情况下，使用VFS访问sftp的代码如下：
    FileSystemOptions fileSystemOptions =new FileSystemOptions();
        SftpFileSystemConfigBuilder sftpFileSystemConfigBuilder = SftpFileSystemConfigBuilder.getInstance();
        sftpFileSystemConfigBuilder.setUserDirIsRoot(fileSystemOptions,false);
        SftpFileSystemConfigBuilder.getInstance().setStrictHostKeyChecking(fileSystemOptions, "no");
        FileObject fileObject = 
    VFS.getManager().resolveFile("sftp://bozb:bozb@10.1.68.45:22/app/bozb/tmp/",fileSystemOptions);
        FileObject[] children = fileObject.getChildren();
        for (FileObject fo : children){
            System.out.println(fo.getName());
        }

     VFS在访问不同的协议时使用的是不同的Provider来处理的，当我们调用VFS.getManager()程序其实是实例话了一个StandardFileSystemManager的实例并调用了其init方法，在init方法中，程序会取加载VFS jar包中org.apache.commons.vfs2.impl.providers.xml这个配置文件，打开这个文件可以看到：
     <provider class-name="org.apache.commons.vfs2.provider.sftp.SftpFileProvider">
        <scheme name="sftp"/>
        <if-available class-name="javax.crypto.Cipher"/>
        <if-available class-name="com.jcraft.jsch.JSch"/>
    </provider>

   上面配置文件中的<if-available>表示的是只有这两个class在classpath中能加载时才会将该Provider加载到StandardFileSystemManager实例。javax.crypto.Cipher是jdk默认提供的，一般都能加载到，但是com.jcraft.jsch.JSch就需要将com.jcraft.jsch加入到类路径才行。
   换句话说，使用vfs访问sftp资源时，除了需要vfs的jar包之外，还需要引入jsch的jar包。
   另外，在eclipse里调试上面的代码的时候，在VFS的getManager方法会出现instance莫名其妙被实例化的问题，但是在idea里就没有这个问题，现在也只能怀疑是eclipse的缺陷了

