# task_manager.rb

class Task
  attr_accessor :title, :done

  def initialize(title)
    @title = title
    @done = false
  end

  def complete!
    @done = true
  end
end

class TaskManager
  def initialize
    @tasks = []
  end

  def add_task(title)
    @tasks << Task.new(title)
  end

  def list_tasks
    @tasks.each_with_index do |task, index|
      status = task.done ? "[✔]" : "[ ]"
      puts "#{index + 1}. #{status} #{task.title}"
    end
  end

  def complete_task(index)
    task = @tasks[index - 1]
    task.complete! if task
  end
end

# Demo
manager = TaskManager.new
manager.add_task("Finish Ruby project")
manager.add_task("Commit code to GitHub")
manager.list_tasks
manager.complete_task(1)
puts "\nAfter completing first task:"
manager.list_tasks
