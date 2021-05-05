# Terrafrom Output

<p> In this lab we will use the previously used code and use output variable to found values of some resources.</p>

<p> We will use different options availble in ouput variable. Output variable can be defined as -</p>

```
output "subnet_list" {
  value = aws_subnet.main[*].id
}

output "private_ip" {
  value       = aws_instance.main[*].private_ip
  description = "The public IP address of the instances"
  depends_on  = [aws_security_group.main]
}

output "public_dns" {
  value       = aws_instance.main[*].public_dns
  description = "The public DNS of the instances"
  sensitive   = true
}

```
  