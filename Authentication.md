You must authenticate before using any of the methods of the `HermodsNovoClient`. Authentication is done using username and password, but it's only valid for a set time (maybe 30 minutes), so you will have to re-authenticate every now and then.

The authentication method is `TryAuthenticateAsync(string username, string password)` and returns a bool on successful completion. The value is `true` if the login succeeds and `false` if it fails. If there's a network error or some other unexpected error then an `Exception` will be thrown.

## Example

This example console application will write "You've successfully logged in!" if the credentials were correct or "Invalid credentials!" if they were incorrect.

```C#
using Hermods.Novo;
using System;
using System.Threading.Tasks;

namespace HermodsNovoConsoleApp
{
    class Program
    {
        static async Task Main(string[] args)
        {
            const string username = "firstname.lastname@domain.com";
            const string password = "SuperSecret123";

            using (var client = new HermodsNovoClient())
            {
                var successfulAuthentication = await client.TryAuthenticateAsync(username, password);

                if (successfulAuthentication)
                {
                    Console.WriteLine("You've successfully logged in!");
                }
                else
                {
                    Console.WriteLine("Invalid credentials!");
                }
            }

            Console.WriteLine("\nPress any key to exit the program.");
            Console.ReadKey();
        }
    }
}
```