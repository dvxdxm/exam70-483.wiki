**Task** là 1 đối tượng đại diện cho 1 công việc nên được hoàn thành. 
- **Task** thì có thể nói cho bạn biết công việc đã hoàn thành hoặc Nếu hệ thống trả về 1 kết quả thì **Task** sẽ cho bạn 1 kết quả.
**Task Schedule** chịu trách nhiệm bắt đầu các task và quản lý nó. Mặc định thì **Task Schedule** sử dụng các **threads** từ **thread pool** để thực thi các **Task**
- **Excuting Task** chỉ có ý nghĩa khi bạn muốn *Thread UI* rảnh rỗi để thực hiện 1 công việc khác hoặc bạn muốn work của bạn chạy trên nhiều nhân CPU.

Các cách khởi tạo **Task** :100: 
1. `Task<Product> tk = new Task.Run(() => { // viết code thực thi của bạn vào đây }); tk.Wait();`
2. `Task<Product> tk = new Task<Product>(() => { // viết code thực thi của bạn vào đây }); tk.Start(); tk.Wait();`\

- Với method *ContinueWith* của **Task** bạn có thể thực hiện các công việc tiếp theo với status của Task
   Ví du: 1. Với task bị canceled:  `tk.ContinueWith((i) => { Console.WriteLine(“Canceled”); }, TaskContinuationOptions.OnlyOnCanceled);`
       hoặc 2. Với task bị False: `tk.ContinueWith((i) => { Console.WriteLine(“Faulted”); }, TaskContinuationOptions.OnlyOnFaulted);`

- Bạn cũng có thể add *child Task* đến *parent Task* nghĩa là *parent Task* chỉ **finished** khi tất cả các *child task* finished

-  Bạn cũng có thể khai báo child Task với ***TaskFactory***:
          Ví dụ  :8ball:  `Task<Int32[]> parent = Task.Run(() =>
            {
                var results = new Int32[3];  
                TaskFactory tf = new TaskFactory(TaskCreationOptions.AttachedToParent, 
                   TaskContinuationOptions.ExecuteSynchronously);
                tf.StartNew(() => results[0] = 0);
                tf.StartNew(() => results[1] = 1);
                tf.StartNew(() => results[2] = 2);
                return results;
            });`


