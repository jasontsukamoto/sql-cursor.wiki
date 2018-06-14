SQL Cursor Example

DECLARE db_cursor CURSOR FOR SELECT employer_user_id, form_id FROM emp.employerForm
DECLARE @employerUserId VARCHAR(255)
DECLARE @formId INT
OPEN db_cursor
FETCH NEXT FROM db_cursor INTO @employerUserId, @formId
WHILE @@FETCH_STATUS = 0
BEGIN
  
  UPDATE emp.employerForm 
  SET created_by = (  
	SELECT last_name + ', ' + first_name
	FROM dbo.EmployerAccountUser
	WHERE employer_user_id = @employerUserId
  )
  where form_id = @formId
  
  FETCH NEXT FROM db_cursor INTO @employerUserId, @formId
END
CLOSE db_cursor
DEALLOCATE db_cursor
  
 