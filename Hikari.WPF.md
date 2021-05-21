### wpf mvvm 模式中，models层需要继承NotificationObject，如下
```
public class MainWindowModel : NotificationObject
    {
        private string _packs;

        public string Packs
        {
            get => _packs;
            set { _packs = value; NotifyPropertyChanged(); }
        }

        private string _versions;

        public string Versions
        {
            get => _versions;
            set { _versions = value; NotifyPropertyChanged(); }
        }
    }
```
### ViewModels层中Command的使用如下：
```
public ICommand LoadedCommand
        {
            get
            {
                return new DelegateCommand<object>(delegate(object obj)
                {
                   // 省略代码
                   ········
                });
            }
        }
```