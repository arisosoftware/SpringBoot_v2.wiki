You said:
我需要用powershell script读取sql server schema，然后根据table, view 生成C# database model code.
ChatGPT said:
你可以通过 PowerShell 脚本来读取 SQL Server 的 schema，并生成 C# 的数据库模型代码。这里有一个大致的流程，分为以下几个步骤：

连接到 SQL Server 数据库，获取数据库 schema 信息。
获取所有表和视图的结构。
根据这些结构生成相应的 C# 模型类代码。
首先，你需要确保已经安装并配置了 SQL Server PowerShell 模块 (SqlServer 模块)，你可以使用以下命令安装该模块：

powershell
Copy
Install-Module -Name SqlServer -Force -AllowClobber
然后，你可以使用以下 PowerShell 脚本读取 SQL Server schema 并生成 C# 模型代码：

PowerShell 脚本示例
powershell
Copy
# 参数：SQL Server连接信息
$serverName = "localhost"
$databaseName = "YourDatabaseName"
$username = "yourUsername"
$password = "yourPassword"

# 创建SQL连接字符串
$connectionString = "Server=$serverName;Database=$databaseName;User Id=$username;Password=$password;"

# 创建SQL连接
$connection = New-Object System.Data.SqlClient.SqlConnection
$connection.ConnectionString = $connectionString
$connection.Open()

# 获取所有表和视图的列表
$query = @"
SELECT TABLE_NAME, TABLE_TYPE
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'dbo'
"@

# 执行查询并加载数据
$command = $connection.CreateCommand()
$command.CommandText = $query
$reader = $command.ExecuteReader()

# 生成C#代码的函数
function Generate-CSharpModel($tableName, $columns) {
    $classCode = "public class $tableName" + " {\n"

    foreach ($column in $columns) {
        $columnName = $column.ColumnName
        $columnType = $column.DataType

        # 映射SQL类型到C#类型
        $csharpType = switch ($columnType) {
            "int" { "int" }
            "varchar" { "string" }
            "nvarchar" { "string" }
            "datetime" { "DateTime" }
            "bit" { "bool" }
            default { "string" }
        }

        $classCode += "    public $csharpType $columnName { get; set; }\n"
    }

    $classCode += "}\n"
    return $classCode
}

# 遍历表和视图并生成模型代码
while ($reader.Read()) {
    $tableName = $reader["TABLE_NAME"]
    $tableType = $reader["TABLE_TYPE"]

    if ($tableType -eq "BASE TABLE" -or $tableType -eq "VIEW") {
        # 获取表的列信息
        $columnQuery = "SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = '$tableName'"
        $columnCommand = $connection.CreateCommand()
        $columnCommand.CommandText = $columnQuery
        $columnReader = $columnCommand.ExecuteReader()

        $columns = @()
        while ($columnReader.Read()) {
            $columns += [PSCustomObject]@{
                ColumnName = $columnReader["COLUMN_NAME"]
                DataType   = $columnReader["DATA_TYPE"]
            }
        }

        # 生成并输出C#类代码
        $modelCode = Generate-CSharpModel -tableName $tableName -columns $columns
        Write-Host $modelCode
        $columnReader.Close()
    }
}

# 关闭连接
$reader.Close()
$connection.Close()
脚本说明
数据库连接：你需要根据你的 SQL Server 数据库配置，替换 $serverName、$databaseName、$username 和 $password 的值来建立数据库连接。

查询数据库 schema：INFORMATION_SCHEMA.TABLES 和 INFORMATION_SCHEMA.COLUMNS 用来获取所有表和视图的结构信息。你可以在查询中指定不同的 schema 或过滤表/视图。

生成 C# 类：脚本会根据表的列信息生成 C# 类代码，假设列类型为 int、varchar、nvarchar、datetime、bit 等，脚本会进行类型映射。如果需要更多类型映射，直接在 switch 语句中添加相应映射。

输出：脚本会在控制台输出每个表或视图的 C# 类代码，你可以将输出重定向到文件中，例如使用 Out-File 将生成的代码保存到文件。

优化和扩展
外键关系：你可以扩展脚本以识别外键关系，并生成相应的导航属性（如 ICollection 类型）。
视图支持：脚本默认支持视图，视图和表的处理方式相似。
复杂类型映射：可以根据实际情况调整类型映射部分，例如支持 decimal、float 等类型。
希望这个脚本能帮助你生成 SQL Server 表和视图的 C# 数据库模型类代码！如果有更具体的需求或遇到问题，随时告诉我！

You said:
请帮我变成C#代码，命令行，.net 4.8
ChatGPT said:
好的，下面是将 PowerShell 脚本转换为 C# 代码的版本。这个版本是一个命令行应用程序，使用 .NET 4.8 版本。它连接到 SQL Server，读取数据库 schema 信息，并根据表和视图的结构生成 C# 数据库模型类。

C# 命令行程序（.NET 4.8）
首先，确保你已经在项目中添加了对 System.Data.SqlClient 的引用。你可以通过 NuGet 包管理器或直接通过 using System.Data.SqlClient 来使用。

创建一个新的控制台应用程序，以下是代码示例：

csharp
Copy
using System;
using System.Collections.Generic;
using System.Data.SqlClient;
using System.Text;

class Program
{
    // 定义数据库连接信息
    private static string serverName = "localhost";
    private static string databaseName = "YourDatabaseName";
    private static string username = "yourUsername";
    private static string password = "yourPassword";

    // 连接字符串
    private static string connectionString = $"Server={serverName};Database={databaseName};User Id={username};Password={password};";

    static void Main(string[] args)
    {
        // 创建 SQL 连接
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            connection.Open();
            
            // 获取所有表和视图
            string query = @"
                SELECT TABLE_NAME, TABLE_TYPE
                FROM INFORMATION_SCHEMA.TABLES
                WHERE TABLE_SCHEMA = 'dbo'
            ";
            
            SqlCommand command = new SqlCommand(query, connection);
            SqlDataReader reader = command.ExecuteReader();

            while (reader.Read())
            {
                string tableName = reader["TABLE_NAME"].ToString();
                string tableType = reader["TABLE_TYPE"].ToString();

                if (tableType == "BASE TABLE" || tableType == "VIEW")
                {
                    // 获取表的列信息
                    List<ColumnInfo> columns = GetColumns(tableName, connection);
                    string modelCode = GenerateCSharpModel(tableName, columns);
                    Console.WriteLine(modelCode);
                }
            }

            reader.Close();
        }
    }

    // 获取表的列信息
    private static List<ColumnInfo> GetColumns(string tableName, SqlConnection connection)
    {
        List<ColumnInfo> columns = new List<ColumnInfo>();

        string columnQuery = $"SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = '{tableName}'";
        SqlCommand columnCommand = new SqlCommand(columnQuery, connection);
        SqlDataReader columnReader = columnCommand.ExecuteReader();

        while (columnReader.Read())
        {
            columns.Add(new ColumnInfo
            {
                ColumnName = columnReader["COLUMN_NAME"].ToString(),
                DataType = columnReader["DATA_TYPE"].ToString()
            });
        }

        columnReader.Close();
        return columns;
    }

    // 根据表的列生成 C# 类代码
    private static string GenerateCSharpModel(string tableName, List<ColumnInfo> columns)
    {
        StringBuilder classCode = new StringBuilder();
        classCode.AppendLine($"public class {tableName}");
        classCode.AppendLine("{");

        foreach (var column in columns)
        {
            string columnName = column.ColumnName;
            string columnType = column.DataType;

            // 映射 SQL 数据类型到 C# 类型
            string csharpType = columnType switch
            {
                "int" => "int",
                "varchar" => "string",
                "nvarchar" => "string",
                "datetime" => "DateTime",
                "bit" => "bool",
                "decimal" => "decimal",
                "float" => "float",
                _ => "string"
            };

            classCode.AppendLine($"    public {csharpType} {columnName} {{ get; set; }}");
        }

        classCode.AppendLine("}");

        return classCode.ToString();
    }

    // 用于表示列的信息
    public class ColumnInfo
    {
        public string ColumnName { get; set; }
        public string DataType { get; set; }
    }
}
代码说明
数据库连接：

你需要在 serverName、databaseName、username 和 password 中配置你的 SQL Server 数据库连接信息。
读取表和视图：

使用 INFORMATION_SCHEMA.TABLES 来获取数据库中的所有表和视图的名称。
如果是表（BASE TABLE）或者视图（VIEW），会继续获取列的详细信息。
获取列信息：

使用 INFORMATION_SCHEMA.COLUMNS 查询每个表的列名和数据类型。
生成 C# 模型类：

根据 SQL 列的数据类型，将其映射到对应的 C# 数据类型，如 int、string、DateTime 等。
为每个表生成一个对应的 C# 类，并输出到控制台。
输出：

控制台输出每个表的 C# 模型类代码。你可以将输出重定向到文件中，或者进一步处理生成的代码。
执行方式
将上述代码保存到一个 C# 控制台应用程序项目中。
通过 Visual Studio 运行该程序。
确保连接信息（serverName、databaseName、username、password）正确无误，且可以成功连接到 SQL Server。
输出示例
如果你在控制台中运行该应用程序，它将输出类似以下的 C# 类：

csharp
Copy
public class YourTableName
{
    public int Column1 { get; set; }
    public string Column2 { get; set; }
    public DateTime Column3 { get; set; }
}
如果你有任何其他问题或需要进一步优化，请随时告诉我！


You said:
要求生成到指定目录，
Rule1:按照schema来建立目录，
Rule 2: 如果appconfig里面有mappingrule: {schema.*} {targetFolder.*} then apply by rule 2.
ChatGPT said:
好的！根据你的要求，下面我会修改 C# 程序来实现以下功能：

根据 schema 创建目录：程序会根据 SQL Server 中的 schema（例如 dbo、Sales 等）来创建相应的目录。
根据 app.config 中的映射规则：如果在 app.config 文件中定义了 mappingRule，程序会根据这些规则将模型类文件生成到指定的目标目录。
步骤
从数据库中获取 schema 信息，并按照 schema 创建目录。
读取 app.config 文件中的 mappingRule 配置，并按照配置规则决定目标目录。
根据表和视图生成 C# 模型类，并将文件保存到对应的目录。
修改后的代码示例
1. 配置 app.config 文件（用于映射规则）
首先，我们需要在 app.config 文件中配置映射规则。app.config 文件可以像下面这样配置：

xml
Copy
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <!-- 其他应用设置 -->
  </appSettings>
  
  <mappingRules>
    <!-- 定义 schema 到目标文件夹的映射规则 -->
    <add key="dbo" value="C:\GeneratedModels\dbo" />
    <add key="Sales" value="C:\GeneratedModels\Sales" />
    <add key="HR" value="C:\GeneratedModels\HR" />
  </mappingRules>
</configuration>
2. 修改后的 C# 代码
下面是修改后的 C# 代码，实现了根据 schema 创建目录，并且通过 app.config 中的规则决定目标文件夹。

csharp
Copy
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data.SqlClient;
using System.IO;
using System.Text;

class Program
{
    // 定义数据库连接信息
    private static string serverName = "localhost";
    private static string databaseName = "YourDatabaseName";
    private static string username = "yourUsername";
    private static string password = "yourPassword";

    // 连接字符串
    private static string connectionString = $"Server={serverName};Database={databaseName};User Id={username};Password={password};";

    static void Main(string[] args)
    {
        // 获取映射规则
        var mappingRules = GetMappingRules();

        // 创建 SQL 连接
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            connection.Open();
            
            // 获取所有表和视图
            string query = @"
                SELECT TABLE_NAME, TABLE_TYPE, TABLE_SCHEMA
                FROM INFORMATION_SCHEMA.TABLES
                WHERE TABLE_SCHEMA = 'dbo'
            ";
            
            SqlCommand command = new SqlCommand(query, connection);
            SqlDataReader reader = command.ExecuteReader();

            while (reader.Read())
            {
                string tableName = reader["TABLE_NAME"].ToString();
                string tableType = reader["TABLE_TYPE"].ToString();
                string schemaName = reader["TABLE_SCHEMA"].ToString();

                if (tableType == "BASE TABLE" || tableType == "VIEW")
                {
                    // 获取列信息
                    List<ColumnInfo> columns = GetColumns(tableName, connection);

                    // 生成 C# 类代码
                    string modelCode = GenerateCSharpModel(tableName, columns);

                    // 根据映射规则获取目标文件夹
                    string targetFolder = GetTargetFolder(schemaName, mappingRules);

                    // 创建目标文件夹（如果不存在）
                    if (!Directory.Exists(targetFolder))
                    {
                        Directory.CreateDirectory(targetFolder);
                    }

                    // 生成目标文件路径
                    string modelFilePath = Path.Combine(targetFolder, $"{tableName}.cs");

                    // 保存 C# 类到文件
                    File.WriteAllText(modelFilePath, modelCode);
                    Console.WriteLine($"Generated: {modelFilePath}");
                }
            }

            reader.Close();
        }
    }

    // 获取映射规则
    private static Dictionary<string, string> GetMappingRules()
    {
        var mappingRules = new Dictionary<string, string>();
        var mappingSection = ConfigurationManager.GetSection("mappingRules") as System.Collections.Hashtable;

        if (mappingSection != null)
        {
            foreach (var key in mappingSection.Keys)
            {
                string schema = key.ToString();
                string targetFolder = mappingSection[key].ToString();
                mappingRules.Add(schema, targetFolder);
            }
        }

        return mappingRules;
    }

    // 获取目标文件夹（根据映射规则）
    private static string GetTargetFolder(string schemaName, Dictionary<string, string> mappingRules)
    {
        if (mappingRules.ContainsKey(schemaName))
        {
            return mappingRules[schemaName];
        }

        // 如果没有映射规则，则按照 schema 创建文件夹
        return Path.Combine("C:\\GeneratedModels", schemaName);
    }

    // 获取表的列信息
    private static List<ColumnInfo> GetColumns(string tableName, SqlConnection connection)
    {
        List<ColumnInfo> columns = new List<ColumnInfo>();

        string columnQuery = $"SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = '{tableName}'";
        SqlCommand columnCommand = new SqlCommand(columnQuery, connection);
        SqlDataReader columnReader = columnCommand.ExecuteReader();

        while (columnReader.Read())
        {
            columns.Add(new ColumnInfo
            {
                ColumnName = columnReader["COLUMN_NAME"].ToString(),
                DataType = columnReader["DATA_TYPE"].ToString()
            });
        }

        columnReader.Close();
        return columns;
    }

    // 根据表的列生成 C# 类代码
    private static string GenerateCSharpModel(string tableName, List<ColumnInfo> columns)
    {
        StringBuilder classCode = new StringBuilder();
        classCode.AppendLine($"public class {tableName}");
        classCode.AppendLine("{");

        foreach (var column in columns)
        {
            string columnName = column.ColumnName;
            string columnType = column.DataType;

            // 映射 SQL 数据类型到 C# 类型
            string csharpType = columnType switch
            {
                "int" => "int",
                "varchar" => "string",
                "nvarchar" => "string",
                "datetime" => "DateTime",
                "bit" => "bool",
                "decimal" => "decimal",
                "float" => "float",
                _ => "string"
            };

            classCode.AppendLine($"    public {csharpType} {columnName} {{ get; set; }}");
        }

        classCode.AppendLine("}");

        return classCode.ToString();
    }

    // 用于表示列的信息
    public class ColumnInfo
    {
        public string ColumnName { get; set; }
        public string DataType { get; set; }
    }
}
代码解释
读取映射规则：

GetMappingRules 方法读取 app.config 中的 <mappingRules> 节点，并将每个 schema 映射到对应的目标文件夹。
ConfigurationManager.GetSection("mappingRules") 用来读取映射规则配置。
根据 schema 生成目录：

GetTargetFolder 方法根据 schema 名称查找映射规则。如果找到了映射规则，就返回对应的文件夹路径；否则默认创建一个新的文件夹路径。
如果目录不存在，会通过 Directory.CreateDirectory 创建目录。
保存 C# 模型类到文件：

每生成一个模型类后，使用 File.WriteAllText 将代码保存到指定的目录。
app.config 配置：

映射规则在 app.config 中的 <mappingRules> 节点定义。例如，dbo schema 的所有模型类将被保存到 C:\GeneratedModels\dbo 目录。
执行步骤
将代码保存到你的 C# 控制台应用程序项目中。
配置好 app.config 中的映射规则。
运行程序，它将自动连接到 SQL Server，读取表和视图，生成 C# 模型类，并将它们保存到按 schema 分类的目录中。
输出示例
如果一切顺利，程序将生成类似以下结构的文件夹和文件：

makefile
Copy
C:\GeneratedModels
    ├── dbo
    │   ├── Table1.cs
    │   └── Table2.cs
    ├── Sales
    │   └── SalesOrder.cs
    └── HR
        └── Employee.cs
如果有其他问题或需求，随时告诉我！


You said:
很不错。
  private static string serverName = "localhost";
    private static string databaseName = "YourDatabaseName";
    private static string username = "yourUsername";
    private static string password = "yourPassword";

也必须放在appconfig里面。

我还要生成dto, 因此配置dto程序文件目录。然后一样是根据table/view/schema call generateDtoClassFile 写新的文件。
ChatGPT said:
了解了！根据你的需求，我们将进行以下修改：

数据库连接信息移到 app.config 中：这样你可以轻松管理配置，而不需要在代码中硬编码。
生成 DTO 类文件：我们将基于表和视图生成 DTO 类文件，并根据 app.config 中配置的路径将它们保存到指定的文件夹。
支持 DTO 配置目录：我们将在 app.config 文件中添加用于配置生成 DTO 文件的目录。
更新后的步骤
将数据库连接信息放入 app.config 中。
在 app.config 中配置 DTO 目录。
根据 table/view/schema 生成 DTO 类文件，并保存到指定的目录。
1. 更新后的 app.config 文件示例
xml
Copy
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <!-- 其他应用设置 -->
  </appSettings>

  <connectionStrings>
    <!-- 数据库连接字符串 -->
    <add name="DatabaseConnection" 
         connectionString="Server=localhost;Database=YourDatabaseName;User Id=yourUsername;Password=yourPassword;" />
  </connectionStrings>

  <mappingRules>
    <!-- 定义 schema 到目标文件夹的映射规则 -->
    <add key="dbo" value="C:\GeneratedModels\dbo" />
    <add key="Sales" value="C:\GeneratedModels\Sales" />
    <add key="HR" value="C:\GeneratedModels\HR" />
  </mappingRules>

  <dtoSettings>
    <!-- DTO 文件输出目录 -->
    <add key="dtoFolder" value="C:\GeneratedDTOs" />
  </dtoSettings>
</configuration>
2. 更新后的 C# 代码
下面是修改后的 C# 代码，它支持从 app.config 读取数据库连接信息和 DTO 文件生成目录，同时生成 DTO 类文件。

csharp
Copy
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data.SqlClient;
using System.IO;
using System.Text;

class Program
{
    // 从 app.config 中读取数据库连接字符串
    private static string connectionString = ConfigurationManager.ConnectionStrings["DatabaseConnection"].ConnectionString;

    static void Main(string[] args)
    {
        // 获取映射规则和 DTO 目录
        var mappingRules = GetMappingRules();
        string dtoFolder = GetDtoFolder();

        // 创建 SQL 连接
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            connection.Open();

            // 获取所有表和视图
            string query = @"
                SELECT TABLE_NAME, TABLE_TYPE, TABLE_SCHEMA
                FROM INFORMATION_SCHEMA.TABLES
                WHERE TABLE_SCHEMA = 'dbo'
            ";

            SqlCommand command = new SqlCommand(query, connection);
            SqlDataReader reader = command.ExecuteReader();

            while (reader.Read())
            {
                string tableName = reader["TABLE_NAME"].ToString();
                string tableType = reader["TABLE_TYPE"].ToString();
                string schemaName = reader["TABLE_SCHEMA"].ToString();

                if (tableType == "BASE TABLE" || tableType == "VIEW")
                {
                    // 获取列信息
                    List<ColumnInfo> columns = GetColumns(tableName, connection);

                    // 生成 C# 类代码
                    string modelCode = GenerateCSharpModel(tableName, columns);

                    // 根据映射规则获取目标文件夹
                    string targetFolder = GetTargetFolder(schemaName, mappingRules);

                    // 创建目标文件夹（如果不存在）
                    if (!Directory.Exists(targetFolder))
                    {
                        Directory.CreateDirectory(targetFolder);
                    }

                    // 生成目标文件路径
                    string modelFilePath = Path.Combine(targetFolder, $"{tableName}.cs");

                    // 保存 C# 类到文件
                    File.WriteAllText(modelFilePath, modelCode);
                    Console.WriteLine($"Generated: {modelFilePath}");

                    // 生成 DTO 类文件
                    string dtoFilePath = Path.Combine(dtoFolder, $"{tableName}Dto.cs");
                    string dtoCode = GenerateDtoClass(tableName, columns);
                    File.WriteAllText(dtoFilePath, dtoCode);
                    Console.WriteLine($"Generated DTO: {dtoFilePath}");
                }
            }

            reader.Close();
        }
    }

    // 获取映射规则
    private static Dictionary<string, string> GetMappingRules()
    {
        var mappingRules = new Dictionary<string, string>();
        var mappingSection = ConfigurationManager.GetSection("mappingRules") as System.Collections.Hashtable;

        if (mappingSection != null)
        {
            foreach (var key in mappingSection.Keys)
            {
                string schema = key.ToString();
                string targetFolder = mappingSection[key].ToString();
                mappingRules.Add(schema, targetFolder);
            }
        }

        return mappingRules;
    }

    // 获取目标文件夹（根据映射规则）
    private static string GetTargetFolder(string schemaName, Dictionary<string, string> mappingRules)
    {
        if (mappingRules.ContainsKey(schemaName))
        {
            return mappingRules[schemaName];
        }

        // 如果没有映射规则，则按照 schema 创建文件夹
        return Path.Combine("C:\\GeneratedModels", schemaName);
    }

    // 获取 DTO 生成文件夹
    private static string GetDtoFolder()
    {
        string dtoFolder = ConfigurationManager.AppSettings["dtoFolder"];
        return dtoFolder ?? "C:\\GeneratedDTOs";  // 默认目录
    }

    // 获取表的列信息
    private static List<ColumnInfo> GetColumns(string tableName, SqlConnection connection)
    {
        List<ColumnInfo> columns = new List<ColumnInfo>();

        string columnQuery = $"SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = '{tableName}'";
        SqlCommand columnCommand = new SqlCommand(columnQuery, connection);
        SqlDataReader columnReader = columnCommand.ExecuteReader();

        while (columnReader.Read())
        {
            columns.Add(new ColumnInfo
            {
                ColumnName = columnReader["COLUMN_NAME"].ToString(),
                DataType = columnReader["DATA_TYPE"].ToString()
            });
        }

        columnReader.Close();
        return columns;
    }

    // 根据表的列生成 C# 类代码
    private static string GenerateCSharpModel(string tableName, List<ColumnInfo> columns)
    {
        StringBuilder classCode = new StringBuilder();
        classCode.AppendLine($"public class {tableName}");
        classCode.AppendLine("{");

        foreach (var column in columns)
        {
            string columnName = column.ColumnName;
            string columnType = column.DataType;

            // 映射 SQL 数据类型到 C# 类型
            string csharpType = columnType switch
            {
                "int" => "int",
                "varchar" => "string",
                "nvarchar" => "string",
                "datetime" => "DateTime",
                "bit" => "bool",
                "decimal" => "decimal",
                "float" => "float",
                _ => "string"
            };

            classCode.AppendLine($"    public {csharpType} {columnName} {{ get; set; }}");
        }

        classCode.AppendLine("}");

        return classCode.ToString();
    }

    // 根据表的列生成 DTO 类代码
    private static string GenerateDtoClass(string tableName, List<ColumnInfo> columns)
    {
        StringBuilder dtoCode = new StringBuilder();
        dtoCode.AppendLine($"public class {tableName}Dto");
        dtoCode.AppendLine("{");

        foreach (var column in columns)
        {
            string columnName = column.ColumnName;
            string columnType = column.DataType;

            // 映射 SQL 数据类型到 C# DTO 数据类型
            string dtoType = columnType switch
            {
                "int" => "int",
                "varchar" => "string",
                "nvarchar" => "string",
                "datetime" => "DateTime",
                "bit" => "bool",
                "decimal" => "decimal",
                "float" => "float",
                _ => "string"
            };

            dtoCode.AppendLine($"    public {dtoType} {columnName} {{ get; set; }}");
        }

        dtoCode.AppendLine("}");

        return dtoCode.ToString();
    }

    // 用于表示列的信息
    public class ColumnInfo
    {
        public string ColumnName { get; set; }
        public string DataType { get; set; }
    }
}
代码说明
数据库连接信息：

数据库连接字符串现在被移动到 app.config 文件中的 <connectionStrings> 节点，这样你可以在配置文件中管理连接信息，而不是在代码中硬编码。
获取 DTO 生成目录：

GetDtoFolder 方法读取 app.config 中的 dtoFolder 设置，决定生成 DTO 文件的目录。你可以通过配置 app.config 来设置这个目录。
生成 DTO 类文件：

新增了 GenerateDtoClass 方法，该方法基于表的列生成 DTO 类代码。然后，我们将这些 DTO 类保存到 dtoFolder 指定的目录中。
文件保存：

与生成模型类文件相同，我们根据表名将 DTO 类代码保存到指定的目录，并且将每个表对应的 DTO 文件保存到 C:\GeneratedDTOs（或者你在 app.config 中指定的目录）。
执行步骤
将更新后的代码保存到 C# 控制台应用程序项目中。
配置好 app.config 中的数据库连接字符串和生成目录。
运行程序，程序会根据数据库中的表生成 C# 模型类和 DTO 类，并将它们保存到相应的文件夹。
生成的文件示例
C# 模型类：

C:\GeneratedModels\dbo\Table1.cs
C:\GeneratedModels\Sales\SalesOrder.cs
DTO 类：

C:\GeneratedDTOs\Table1Dto.cs
C:\GeneratedDTOs\SalesOrderDto.cs
这样，你的程序就能够生成 C# 模型类和 DTO 类，并按照指定的规则保存到对应的目录。如果有任何问题或进一步的需求，欢迎随时告诉我！



 


Attach

Search

Reason

Voice
ChatGPT can make mistakes. Check important info.
?
