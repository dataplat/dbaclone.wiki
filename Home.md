# dbaclone?! What is that?

<style type="text/css">
    .image-left {
      display: block;
      margin-left: auto;
      margin-right: auto;
      float: right;
    }
</style>

![dbaclone](images/dbaclone_logo_120.png){: .image-left }

dbaclone is a PowerShell module dedicated to the provisioning of databases using virtual disk technology.
Why use this module?

Provisioning databases from our production servers has been a pain since the dawn of the DBA.

Nowadays we’re dealing with databases that are terabytes in size and some of even work with databases that stretch the imagination for the most of us.

You want to have a tool that enables you to create an image of your database and clone your image to one or more servers in a matter of minutes.
Not only to speed up your work, but also use less disk space per clone, ~300MB. The only limit is that your database has to fit within 64TB.

Create multiple clones of the same image on the same SQL Server instance and test your changes with a precision you never thought of before.

Instead of spending hours or maybe days provisioning databases to all your developers and/or servers you can now create isolated copies of your databases with ease.

## How to start

You can start by [downloading](https://github.com/sqlcollaborative/dbaclone/wiki/Download) the module and read the documentation how to manage the module.
