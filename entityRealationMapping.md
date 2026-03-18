JPA Relationships Cheat Sheet
1. One-to-One
Definition: One entity is associated with exactly one other entity.
Example: User ↔ Profile

Owning Side: Has @JoinColumn (foreign key).
Inverse Side: Uses mappedBy.

Java

Copy code
@Entity
class User {
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "profile_id")
    private Profile profile;
}

@Entity
class Profile {
    @OneToOne(mappedBy = "profile")
    private User user;
}
Diagram:


Copy code
User ────1:1──── Profile
(FK in User table → profile_id)
2. One-to-Many / Many-to-One
Definition: One entity relates to many; many relate to one.
Example: Department → many Employees

Owning Side: @ManyToOne (foreign key in child table).
Inverse Side: @OneToMany(mappedBy = "...").

Java

Copy code
@Entity
class Department {
    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();
}

@Entity
class Employee {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
}
Diagram:


Copy code
Department ────1:N──── Employee
(FK in Employee table → department_id)
3. Many-to-Many
Definition: Many entities relate to many others.
Example: Student ↔ Course

Owning Side: Defines @JoinTable.
Inverse Side: Uses mappedBy.

Java

Copy code
@Entity
class Student {
    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private List<Course> courses;
}

@Entity
class Course {
    @ManyToMany(mappedBy = "courses")
    private List<Student> students;
}
Diagram:


Copy code
Student ────M:N──── Course
(Join Table: student_course)
Key Defaults & Best Practices
Relationship	Default Fetch	Owning Side	Foreign Key Location
One-to-One	EAGER	@JoinColumn side	Owning table
One-to-Many	LAZY	@ManyToOne side	Child table
Many-to-One	EAGER	@ManyToOne side	Child table
Many-to-Many	LAZY	@JoinTable side	Join table
Tips:

Use LAZY loading for performance unless you always need related data.
Always set both sides of bidirectional relationships in code.
Use orphanRemoval = true to auto-delete unlinked children.
Avoid unnecessary bidirectional mappings to prevent infinite loops in JSON serialization.
