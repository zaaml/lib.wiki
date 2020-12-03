This tutorial shows how to create a simple WPF application and use Zaaml UI components within it.

### Source code
The source code for this tutorial is available in [Zaaml examples repo](https://github.com/zaaml/examples/tree/master/source/Tutorials/GettingStarted)

### Prerequisites
This tutorial requires _Visual Studio 2019_ and _.NET 5_ installed on your machine.

### 1. Create a new WPF Application project
- Open Visual Studio and select **Create a new project** under the **Get started** menu.
- In the **Language** dropdown, select **C#**.
- Select the **WPF App (.NET)** template and then select **Next**.
- Enter the project name ```ZaamlStart``` and then select **Create**.

### 2. Add Zaaml library dependencies using NuGet (or in csproj manually)
#### Using Nuget:
Open **Package Manager Console** and execute the following commands:\
```  
Install-Package Zaaml.UI -Prerelease
Install-Package Zaaml.Themes.Metro -Prerelease
```
#### Manually in csproj:
```xml
<ItemGroup>
  <PackageReference Include="Zaaml.UI" Version="*-*"/>
  <PackageReference Include="Zaaml.Themes.Metro" Version="*-*" />
</ItemGroup>
```

### 3. Modify the content of the following files:
#### ```App.xaml.cs```
```cs
using Zaaml.PresentationCore.Theming;
using Zaaml.Theming;

namespace GettingStarted
{
  public partial class App
  {
    public App()
    {
      // Enable Metro Office theme
      ThemeManager.ApplicationTheme = Themes.MetroOffice;
    }
  }
}
```
#### ```MainWindow.xaml.cs```
```cs
using System.Collections.Generic;
using System.Linq;
using Zaaml.UI.Controls.ListView;

namespace GettingStarted
{
  public partial class MainWindow
  {
    public MainWindow()
    {
      InitializeComponent();
    }

    public List<string> ListData { get; } = new List<string>(Enumerable.Range(0, 1000).Select(i => $"List Item {i}"));
  }

  public sealed class ListViewFilter : ListViewItemTextFilter<string>
  {
    protected override bool Pass(string item)
    {
      return item.Contains(FilterText);
    }
  }
}
```
#### ```MainWindow.xaml```
```xaml
<zm:AppWindow
  x:Class="GettingStarted.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
  xmlns:zaamlStart="clr-namespace:GettingStarted"
  xmlns:zm="http://schemas.zaaml.com/xaml"
  Title="Zaaml Getting Started Tutorial"
  WindowStartupLocation="CenterScreen"
  Width="400"
  Height="300"
  mc:Ignorable="d">

  <zm:DockPanel Spacing="10">

    <zm:HeaderedContentControl zm:DockPanel.Dock="Top"
                               Header="List Filter:">
      <!--  Filter TextBox used to filter ListView items  -->
      <zm:FilterTextBox x:Name="ListViewFilter" />
    </zm:HeaderedContentControl>

    <!--  ListView control  -->
    <zm:ListViewControl
      ItemsSource="{Binding Path=ListData, RelativeSource={RelativeSource FindAncestor, AncestorType=zm:AppWindow}}">
      <zm:ListViewControl.ItemsFilter>
        <zaamlStart:ListViewFilter Delay="0:0:0.2"
                                   FilterText="{Binding Path=FilterText, ElementName=ListViewFilter}" />
      </zm:ListViewControl.ItemsFilter>

      <zm:ListViewControl.ItemGenerator>
        <!--  Generator used to create ListView items  -->
        <zm:ListViewItemGenerator>
          <zm:ListViewItemTemplate>
            <!--  ListView item template  -->
            <zm:ListViewItem Content="{Binding}" />
          </zm:ListViewItemTemplate>
        </zm:ListViewItemGenerator>
      </zm:ListViewControl.ItemGenerator>
    </zm:ListViewControl>
  </zm:DockPanel>

</zm:AppWindow>
```
### 4. Build and run the application.
The following application will be started:\
![](/zaaml/lib/wiki/images/GettingStartedApp.png)